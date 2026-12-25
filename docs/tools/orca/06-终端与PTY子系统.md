# 06 · 终端与 PTY 子系统

[← 上一篇：RPC 协议与 IPC 桥接](./05-RPC协议与IPC桥接.md) | [返回索引](./README.md) | [下一篇：多智能体编排 →](./07-多智能体编排.md)

---

## 6.1 五段式结构

终端能力被切成五段，每段只干一件事：

```mermaid
flowchart LR
  X["xterm.js 渲染<br/>renderer/components/terminal-pane"] -->|"pty:write / pty:resize"| P["preload 桥<br/>preload/api/terminal/*"]
  P -->|"Electron IPC"| C["PtyController<br/>main/ipc/pty/runtime/controller.ts"]
  C -->|"daemon socket 协议"| D["DaemonServer<br/>main/daemon/"]
  D -->|"pty-bridge-v1 帧"| H["orca-terminal-host (Rust)<br/>native/orca-terminal-host"]
  H --> S["真实 shell / agent 进程"]
```

| 段 | 职责 | 关键文件 |
|---|---|---|
| 渲染 | 显示、键盘、选中、搜索、图片、连字 | `renderer/src/components/terminal-pane/`（含 `pty-transport/`） |
| 桥 | 类型化转发 | `preload/api/terminal/pty-bridge*.ts` |
| 控制器 | 会话寻址、权限、pane 绑定、钩子、前台进程确认 | `main/ipc/pty/runtime/controller.ts`（9.8 KB 装配入口）+ `runtime/operations.ts` |
| 守护进程 | 会话托管、VT 状态、scrollback、附着/重放、握手与换手 | `main/daemon/{server,sessions,terminal-host,transport,history}/` |
| PTY 宿主 | 只拿 PTY 句柄、拉起子进程、审批字节读写、上报退出 | `native/orca-terminal-host/src/{main,pty_session,server,unix_pty,windows_conpty}.rs` |

**边界是强制的**：Rust 宿主里不允许出现 VT 仿真、屏幕快照、worktree/tab/agent 等产品概念。CI 用 `daemon-protocol-bump.test.ts` 的禁止词检查与依赖检查来守这条线。

---

## 6.2 PtyController：装配而非实现

`installPtyRuntimeController(deps)` 把一大批操作函数挂到 `runtime.setPtyController({...})` 上。它体现的设计是：

- **控制器不持有状态**，状态在 Runtime 与 daemon。
- 每个操作都按"是否需要等本地 PTY 启动完成"来分叉：`awaitLocalPtyStartup(connectionId)` 保证 App 启动或 daemon 重启期间发出的请求会落到新 daemon。
- **pane 创建有预留（reservation）机制**：`claimRuntimePaneCreate(makePaneSpawnReservationKey(...))` 防止同一 pane 并发 spawn 出两个进程。
- 提供 `prepareCodexAccountRestart` 这类"跨账户重启"的专用准备，说明控制器层已经承接了部分 Agent 语义。

主要操作族：

| 族 | 代表函数 | 说明 |
|---|---|---|
| 生命周期 | `spawn` / `kill` / `stopAndWait` / `retireRejected` | 起停与"被拒绝的 PTY 清理" |
| 附着 | `attach` / `adoptStablePane` | 恢复或接管已有 pane（含跨 daemon 重启） |
| 输入输出 | `write` / `resetInputModes` / `repaint` | 写入、输入模式复位、请求重绘 |
| 尺寸 | `resize` / `getSize` | 含 cell 尺寸（`PtyCellSize`）用于精确像素对齐 |
| 观测 | `inspectProcess` / `getForegroundProcess` / `confirmShellForeground` / `hasChildProcesses` / `probeLiveness` / `listProcesses` | 前台进程确认是"Agent 是否还在跑"的核心证据 |
| 快照 | `serializeProviderBuffer` / `canProvideAuthoritativeBufferSnapshot` | 窗口重载后恢复画面 |
| 恢复 | `adoptTerminalOrphansFromInventory` | 认领"没人认领但还活着"的终端 |

---

## 6.3 daemon：会话的真正持有者

### 6.3.1 启动与进程作用域

`daemon-entry.ts` 的启动顺序值得逐条看（这也是跨平台健壮性的样本）：

1. `withHostProcessBootstrap` + `claimHostMallocTunables` + `dropInheritedOrcaIdentityEnv` —— 清掉继承的环境身份，避免子进程误认属于别的 Orca。
2. `setDaemonProcessName()` —— 进程名可辨识，便于任务管理器/`ps` 排查。
3. 解析参数（socket、token、pid、launchNonce、appVersion、spawnerExecPath…）。
4. `readCurrentDaemonReadyIdentity` + `readSystemBootId` —— 写入"就绪身份"，**boot id 用于防止 PID 复用误判**（"later boot reads this record as gone even when another process reuses its pid"）。
5. `ownFreshDaemonScope` / `initializeTerminalScopes` —— Linux cgroup / Windows Job Object / macOS 进程作用域，把终端进程资源纳入可回收范围。
6. `createTerminalHostScopeController` + `configureDetachedRustPtyHost` —— 分离模式的 Rust PTY Host 使用自己的作用域，**以便 App 升级后 PTY 仍存活**。
7. macOS 额外做 TCC（屏幕录制/辅助功能）登录 shell 预检。

### 6.3.2 会话状态

```ts
export type SessionState = 'created' | 'spawning' | 'running' | 'exiting' | 'exited'
export type ShellReadyState = 'pending' | 'ready' | 'timed_out' | 'unsupported'
```

`ShellReadyState` 的存在说明一件事：**"进程起来了"与"shell 能接受输入了"不是一回事**。Orca 会等待提示符就绪（或超时降级），否则 Agent 的第一条命令会丢字符。

### 6.3.3 请求类型（`daemon-rpc-contract.ts`）

| 请求 | 作用 |
|---|---|
| `createOrAttach` | 创建或附着会话；参数极多：`cols/rows/cell`、`cwd/env/envToDelete`、`command`、`startupNotice`、`startupCommandDelivery`、`launchAgent`、`isRecognizedAgentLaunch`、`attachOnly`、`shellOverride`、`terminalShellArgs`、`shellStartupArgs`、WSL 发行版、PowerShell 实现选择、`cancelAfterMs`、`spawnIntent`、`agentSessionEnsure`… |
| `cancelCreateOrAttach` | 客户端超时后取消，防止"孤儿 PTY"被发布（服务端栅栏） |
| `write` / `resize` / `kill` / `clear` | 基础控制 |
| `inspectProcess` / `getForegroundProcess` / `confirmForegroundProcess` / `confirmShellForeground` | 前台进程证据 |
| `setLaunchNote` / `getSize` / `ping` / 健康检查（磁盘、异步 IO、PTY spawn、系统解析器） | 运维与诊断 |
| handover 相关 | 见 6.5 |

### 6.3.4 附着与重放

daemon 保留 scrollback 与 headless VT 状态，窗口重载/手机接入时走 `attach`：

- 增量重放（history seed transfer，协议 v30+）；
- 提供 `TerminalSnapshot`（快照 + 可选序列化器代际）；
- 若渲染侧序列化器不可用，则用 daemon 的权威 buffer 快照。

这解决了 Electron 应用的老问题：**窗口刷新即丢屏**。

---

## 6.4 Rust PTY Host

### 6.4.1 两种模式

| 模式 | 启动 | 特征 |
|---|---|---|
| 分离服务器（默认，daemon 使用） | `--listen <endpoint> --token-file <path> ...` | Unix socket（`0o600` + peer UID 校验）或 Windows 受 ACL 保护的命名管道；常量时间比对 bearer token；**PTY 句柄跨 JS daemon 升级存活** |
| stdio 桥 | `--pty-bridge` 或无参数 | 作为直接子进程，随父进程 stdio 关闭而退出；用于内嵌/测试 |

### 6.4.2 实时换手（handover）

协议 v69+ 支持：

1. `prepareHandover` —— 在**精确因果屏障**处冻结流，缓冲输出与退出事件（每 PTY 上限 4 MiB，绝不丢弃 `exit`/`inputClosed`）。
2. 新 daemon 用 `hello { claimController: true, startBuffered: true }` 原子地驱逐旧 controller 并接管既有 PTY。
3. `resumeStream` —— 排空缓冲，**零丢失**。

这是"升级不杀终端"的核心机制，也是本项目最硬核的工程细节之一。

### 6.4.3 线协议 `pty-bridge-v1`

每帧 `[u32 BE payload_len][u8 kind][payload]`，上限 16 MiB：

| kind | 方向 | 载荷 |
|---|---|---|
| `0x01 CMD_JSON` | daemon → host | `{ id, op }` 命令信封 |
| `0x02 CMD_WRITE` | daemon → host | `[pty_id][bytes]` |
| `0x03 CMD_FENCED_WRITE` | daemon → host | `[pty_id][expected_fg_pgid][bytes]` —— 防止把字节写到错误的前台进程 |
| `0x81 EVT_JSON` | host → daemon | 命令回复与事件 |
| `0x82 EVT_DATA` | host → daemon | `[pty_id][fg_pgid][bytes]` |

`CMD_FENCED_WRITE` 是个值得注意的设计：写入时携带"期望的前台进程组"，宿主校验不符就拒绝——避免把 Agent 的指令写进用户刚 `Ctrl-Z` 出来的 shell。

### 6.4.4 平台行为

| 平台 | 实现要点 |
|---|---|
| Unix | `portable-pty`，开启 `IUTF8`，保留逻辑符号链接的 `PWD`；dispose 时先 `SIGHUP`，300 ms 后 `SIGKILL` 补刀 |
| Windows | 直接 `CreatePseudoConsole`（`dwFlags = 0` 规避 `PSEUDOCONSOLE_INHERIT_CURSOR` 挂起与 `conpty.dll` 搜索顺序劫持）；子进程先挂起、加入 kill-on-close Job Object、再恢复；`PATHEXT` 净化；`activeProcessLimit` 映射到 Job 限制 |

### 6.4.5 流控与资源上限

- 每会话 **16 MiB 写队列**，由专用写线程排空。
- Unix master 设 `O_NONBLOCK` 并有停滞写上限：`Ctrl-S`/XOFF 或 `SIGSTOP` 的子进程不能把宿主卡死。
- 背压通过 `pause`/`resume`（暂停 reader）实现。
- 退出后 macOS 主动释放 allocator 页。

---

## 6.5 输出通路与批处理

daemon 到主进程的输出不是逐字节转发：

```
daemon/sessions/session.rs 输出
  → daemon/transport/stream/daemon-stream-data-batcher.ts   （按帧/时间批处理）
  → ipc/pty/provider/bind-listeners.ts                      （解帧、路由到 PTY）
  → runtime/terminal/output/pty-output-ingestion.ts          （onPtyData：VT 状态、标题、Agent 推断）
  → ipc/pty/delivery/payload.ts                              （pty:data）
  → preload 桥
  → renderer/components/terminal-pane/pty-transport/delivery/pty-dispatcher.ts
```

批处理（batcher）与 ack 节奏（`terminal-multiplex-ack-pacing` 基准）是为了在**手机弱网**与**大输出**（如 `yes`、构建日志）下不把 IPC 通道打爆。

---

## 6.6 会话身份：paneKey / handle / incarnation

终端子系统里同时存在三套标识，容易混淆：

| 标识 | 形态 | 作用 |
|---|---|---|
| `paneKey` | 由 `tabId + leafId` 生成的稳定键 | UI 布局单位，跨重启稳定 |
| `terminal handle` | `term_<uuid>` | 对外 RPC 寻址单位（CLI、编排都用它） |
| `process_incarnation` | 进程实例标识（含 boot id） | 判断"还是不是那个进程"；防 PID 复用 |

编排层大量使用 `assignee_handle`、`assignee_pane_key`、`process_incarnation` 三件套来裁定"完成权"，正是因为有这三层身份才可能做到"陈旧 worker 不能谎报完成"。

---

## 6.7 失败语义：为什么有 `start_unknown` / `stop_unknown`

编排层的 worker 状态里有 `start_unknown`、`stop_unknown`，终端层配套有"未证明退出"的概念：

| 情形 | 错误直觉 | Orca 的处理 |
|---|---|---|
| 没收到进程退出事件 | 认为已退出 | 标记为 unknown，**不自动重派**，避免两个 Agent 同时改同一外部资源 |
| 启动超时但进程可能已起 | 直接判定失败 | 记录 `start_unknown`，等待证据（进程树查询、前台进程、boot id 对账） |
| 收到延迟心跳 | 认为还活着 | `recordHeartbeat` 只更新 `dispatched` 状态的行的 `last_heartbeat_at`，防止旧尝试掩盖新重试 |

这套语义贯穿第 07 篇的编排状态机。

---

## 6.8 关键源码索引

| 关注点 | 路径 |
|---|---|
| 控制器装配 | `src/main/ipc/pty/runtime/controller.ts` |
| 控制器操作 | `src/main/ipc/pty/runtime/operations.ts`、`inventory-operations.ts`、`provider-buffer-snapshot.ts` |
| daemon 启动 | `src/main/daemon/daemon-entry.ts` |
| daemon 服务 | `src/main/daemon/server/daemon-main.ts`、`daemon-server.ts`、`daemon-request-router.ts` |
| daemon 会话 | `src/main/daemon/sessions/session.ts`、`terminal-host/terminal-host.ts` |
| daemon 协议 | `src/main/daemon/protocol/daemon-rpc-contract.ts`、`daemon-protocol-version.ts` |
| 流批处理 | `src/main/daemon/transport/stream/daemon-stream-data-batcher.ts` |
| Rust 宿主 | `native/orca-terminal-host/src/{main,pty_session,server,unix_pty,windows_conpty}.rs` |
| Rust 宿主说明 | `native/orca-terminal-host/README.md` |
| 渲染侧 | `src/renderer/src/components/terminal-pane/` |

---

[← 上一篇：RPC 协议与 IPC 桥接](./05-RPC协议与IPC桥接.md) | [返回索引](./README.md) | [下一篇：多智能体编排 →](./07-多智能体编排.md)
