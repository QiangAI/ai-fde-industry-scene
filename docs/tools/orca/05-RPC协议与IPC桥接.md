# 05 · RPC 协议与 IPC 桥接

[← 上一篇：Runtime 运行时内核](./04-Runtime运行时内核.md) | [返回索引](./README.md) | [下一篇：终端与 PTY 子系统 →](./06-终端与PTY子系统.md)

---

## 5.1 两条通道，一个原则

Orca 的客户端→主进程有两条通道：

| 通道 | 场景 | 实现 | 特征 |
|---|---|---|---|
| **RPC** | 窗口、CLI、手机、配对桌面、Web 客户端都要用 | `src/main/runtime/rpc/` | 跨进程可复用，有权限、有幂等、有版本协商 |
| **IPC** | 仅桌面壳能做（弹对话框、开窗口、系统菜单、托盘） | `src/main/ipc/` + `src/preload/api/` | 轻量、同机同进程信任 |

官方对边界的表述很直接：**如果 CLI、手机或另一台电脑也可能需要，就做成 RPC 而不是 IPC**。

---

## 5.2 协议信封

`src/main/runtime/rpc/core.ts` 定义线格式：

```ts
export type RpcRequest = {
  id: string
  authToken: string
  method: string
  params?: unknown
  orchestrationContractVersion?: number
  orchestrationRequestId?: string
  orchestrationPeerRun?: unknown          // 不可信：仅配对 Orca 才接受
  compatibilityInvocationId?: string
  orchestrationCompatibilityEvidence?: OrchestrationCompatibilityEvidence
  expectedRuntimeSource?: unknown         // 不可信：runtime-source-admission 校验
  executionHost?: unknown                 // 手机指定的目标主机
  binaryChannel?: unknown                 // 二进制帧通道
  stream?: boolean
}

export type RpcSuccess = { id: string; ok: true; result: unknown; streaming?: true; _meta: { runtimeId: string } }
export type RpcFailure = { id: string; ok: false; error: { code: string; message: string; data?: unknown }; _meta: { runtimeId: string } }
```

要点：

- 所有不可信字段都在类型注释里显式标注 `Untrusted`，并且**在使用点**校验，而不是在入口一次性信任。
- 成功/失败共用 `id` 与 `_meta.runtimeId`，流式响应用 `streaming: true` + 多次 `reply()`。
- `_meta.runtimeId` 让客户端能识别"我连的还是不是同一个 Runtime"（daemon 换代、orcad 重启）。

### 传输层

| 传输 | 文件 | 用途 |
|---|---|---|
| Unix socket / Windows 命名管道 | `rpc/server/runtime-rpc-socket-start.ts`、`runtime-rpc-lifecycle.ts` | 本机标准通道 |
| WebSocket | `rpc/server/runtime-rpc-websocket-dispatch.ts` | 手机、配对桌面、远程 |
| MessagePort | 桌面后端子进程 | `ORCA_DESKTOP_CORE_OWNER=backend` 时转发 |
| stdio | 原生助手 | 非 RPC，走各自的 framed 协议 |

Runtime 元数据（socket 路径、token、pid、版本）写在元数据文件里，CLI 靠它"发现"正在运行的 Runtime（`rpc/server/runtime-metadata.ts`、`runtime-metadata-ownership-watch.ts`）。

---

## 5.3 分发流程（`RpcDispatcher`）

`src/main/runtime/rpc/dispatcher.ts` 是控制面最关键的 300 行。

```mermaid
flowchart TD
  A["dispatch(request)"] --> B["traceTrackedRpcCall<br/>慢调用可观测"]
  B --> C["admit()<br/>lazy 加载方法组"]
  C --> D{"准入检查<br/>token / caller scope / 方法存在 / 传输支持"}
  D -- 拒绝 --> E["mapDispatcherError"]
  D -- 通过 --> F["resolveOrcadFeatureRequirement<br/>orcad 能力就绪等待"]
  F --> G["routeClientHostedBrowserRpc<br/>浏览器由客户端托管？"]
  G -- handled --> H["返回结果"]
  G -- 未处理 --> I["routeDesktopBrowserBridgeRpc"]
  I -- handled --> H
  I -- 未处理 --> J["OrchestrationDispatchRouting<br/>旧版协调者 / 远端归属"]
  J --> K["runWithMutationReceipt<br/>幂等回执"]
  K --> L["handler(params, ctx)"]
  L --> M["successResponse / error"]
```

关键步骤解读：

| 步骤 | 文件 | 说明 |
|---|---|---|
| 懒加载方法组 | `rpc/lazy-rpc-method-group.ts`、`methods/lazy-rpc-method-groups.ts` | 启动只注册"需要立刻可用"的方法；其余按方法名前缀在首次调用时导入。`exactNames` 处理不合前缀的，`streamingNames` 处理流式方法 |
| 准入 | `rpc/dispatch/rpc-request-admission-prologue.ts`、`server/runtime-rpc-request-admission.ts` | token、设备、caller scope、方法是否对该 caller 可见 |
| 特性等待 | `rpc/startup/orcad-readiness.ts` | `orcad` 冷启动时某些能力尚未就绪，请求先挂起而不是报错 |
| 浏览器分流 | `desktop-browser-bridge/`、客户端托管 browser | 浏览器可能由窗口 side 承载，RPC 要能路由过去 |
| 编排路由 | `rpc/orchestration/orchestration-dispatch-routing.ts` | 老版本协调者兼容、远端拥有的 worker 请求转发 |
| 幂等回执 | `mutation_receipts` 表 | 见 5.5 |
| 错误映射 | `rpc/responses/dispatcher-error-response.ts` | 统一错误码（`lifecycle_conflict`、`task_not_startable`、`method_not_found`…） |

---

## 5.4 方法注册与可见性

### 5.4.1 域划分

`src/main/runtime/rpc/methods/` 下有 **43 个域目录**：

```
accounts  agent-conversations  agent-hooks  agent-launch  artifacts  automations
browser   client-events  client-state  client-writes  clipboard  computer
connectors  emulator  files  history  host-management  integrations  link-preview
mobile-delivery  native-chat  notifications  orcad  orchestration  paired-server-asks
pairing  plugins  preflight  projects  reference  session-tabs  sidebar-inputs
skills  source-control  speech  ssh  structured-sessions  terminal  updater
window-ownership  workspace-layout  workspace-ports  workspaces
```

其中 `orchestration/` 最大（223 个文件），内部再分 `access / federation / gates / messaging / runs / structured-workers / worker`。

### 5.4.2 方法声明

每个方法是一个声明对象，至少包含：

```ts
{
  name: 'terminal.send',
  params: TerminalSendParamsSchema,   // zod，来自 src/shared/rpc-contract/
  handler: async (params, ctx) => {...},
  permission: 'owner' | ...,          // 配对客户端需要被授予什么
  share: notShared('workspace'),      // 只共享 Agent 聊天的队友能否调用
  requires: ...                       // orcad 特性要求
}
```

- **参数 schema** 放在 `src/shared/rpc-contract/<domain>/`，供客户端与服务端共用。
- **方法类型目录** 由 `pnpm generate:rpc-params-catalog` 生成，供手机/CLI/插件消费；不生成则 `tc:node` 失败。
- **手机白名单**：`server/runtime-rpc-mobile-method-routing.ts`，没有路由的方法对手机直接拒绝。
- **队友权限**：`rpc/callers/teammate-method-classes.json` 逐个声明，并有测试逐个点名"还缺决定的"。

### 5.4.3 为什么这样设计

方法数量级是 600+，若启动时全部 `import`，主进程启动会被拖垮。用"前缀分组懒加载 + 生成式参数目录"在**启动速度**与**可发现性**之间取舍。代价是：静态阅读时找不到"全部方法的清单"，只能靠 grep 或生成产物。

---

## 5.5 幂等：mutation_receipts

网络抖动、手机切网、CLI 重试都可能让同一请求到达两次。Orca 的答案是把回执写进数据库：

```sql
CREATE TABLE mutation_receipts (
  caller_fingerprint TEXT NOT NULL,
  request_id         TEXT NOT NULL,
  method             TEXT NOT NULL,
  payload_hash       TEXT NOT NULL,
  state              TEXT NOT NULL DEFAULT 'pending' CHECK(state IN ('pending','completed')),
  receipt            TEXT,
  created_at         TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at         TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (caller_fingerprint, request_id)
);
```

语义：

1. 同一 `(caller_fingerprint, request_id)` 再次到达 → 先比对 `payload_hash`；不一致则视为客户端错误。
2. `state='pending'` 表示"上次执行到一半"——此时不允许简单重放，要按方法语义处理（可能产生副作用已发生）。
3. `state='completed'` 且有 `receipt` → 直接返回上次结果。
4. 回执归属由"谁拥有该 worker 的服务器"决定（注释：*the server that owns the worker keeps the receipt, under the caller's scoped key*）。

`mutation_caller_identities(transport, caller_fingerprint)` 把传输标识映射到稳定指纹，保证同一条 socket 重连后仍能识别为同一调用方。

---

## 5.6 版本与兼容

Orca 的兼容策略不是"协议版本号一把梭"，而是**多维度版本**：

| 维度 | 体现 | 处理方式 |
|---|---|---|
| 方法存在性 | 旧 host 返回 `method_not_found` | 客户端要定义"老服务器上展示什么"，而不是崩 |
| 编排契约版本 | `ORCHESTRATION_CONTRACT_VERSION` 写入 `dispatch_contexts.contract_version` | 兼容旧协调者、旧 worker |
| daemon 协议 | `PROTOCOL_VERSION = 75` + 每个能力独立版本号 | 旧 daemon 忽略未知字段/请求 |
| RPC 能力 | `RuntimeCapability`（`shared/remote-runtime/protocol/protocol-version.ts`） | 客户端按 capability 决定 UI |
| 数据库 schema | `user_version` + `migrate-vNN.ts` 增量迁移 | 见第 08 篇 |
| 客户端类型 | compat tags（`compat:list` 脚本可列） | 静态分析门禁 |

`rpc/runtime-passthrough-codes.ts` 定义了可以直接透传给客户端的错误码集合——避免把内部异常细节暴露成协议。

---

## 5.7 IPC 桥

### 5.7.1 三段式结构

```
src/main/ipc/<domain>/            # 处理逻辑 + ipcMain.handle
src/preload/api/<domain>/*-api.ts # 类型
src/preload/api/<domain>/*-bridge.ts # ipcRenderer.invoke 调用
src/preload/index.ts              # 汇总成 window.api
```

`src/preload/index.ts` 只做汇总，实测暴露 **107 个命名空间**（`app`、`platform`、`pty`、`git`、`browser`、`worktrees`、`repos`、`skills`、`automations`、`nativeChat`、`aiVault`、`runtime`…）。类型集中在 `src/preload/api-types.ts`。

### 5.7.2 懒注册

并非所有 handler 都在启动时注册。`src/main/ipc/register-core-handlers/` 下：

- `register-core-handlers.ts` —— 核心 handler 清单；
- `lazy-rare-ipc-handlers.ts` —— 低频 handler 分组，首次使用时才注册。

这与 RPC 的懒加载是同一思路。

### 5.7.3 Web 客户端的"降级实现"

Web 客户端没有 Electron，但复用同一份 UI。它的做法是**重写 `window.api`**：

```
src/renderer/src/web/web-preload-api.ts
```

- 有 RPC 对应的方法 → 转成 `callRuntimeRpc`。
- 没有实现的方法 → 记一条警告并返回默认值（不抛异常，保证 UI 不白屏）。

这意味着：新增 IPC handler 必须同时考虑"Web 客户端上它是什么行为"，否则会出现静默失效。

---

## 5.8 客户端调用侧

渲染进程不直接写 RPC 方法名，而是走统一封装：

```
src/renderer/src/runtime/rpc/calls/runtime-rpc-call.ts   // callRuntimeRpc
src/shared/rpc-contract/rpc-result-by-method.ts          // 结果类型映射
```

`callRuntimeRpc` 的特点：

- 目标可以是本地 Runtime 或某个远程 Runtime（`target` 参数）。
- 返回值类型由 `rpc-result-by-method.ts` 与方法名联合类型推导，**Handler 改动会导致客户端类型检查失败**——这是项目在 600+ 方法规模下维持类型安全的关键。
- 客户端侧还有 35 个域目录（`renderer/src/runtime/{terminal,git,workspaces,browser,...}`），把原始 RPC 包装成业务函数。

CLI 侧同理：`src/cli/dispatch/dispatch.ts` + `handler-group-manifest.ts` 把命令映射到 RPC。

---

## 5.9 安全要点（RPC 面）

| 风险 | 措施 |
|---|---|
| 未授权本机连接 | socket 文件权限 0o600 / Windows ACL；token 文件同样限权 |
| 手机越权 | 设备配对 + E2EE + 方法白名单 + `permission` 声明 |
| 队友越权 | `teammate-method-classes.json` + `hostWindow` 效果声明 |
| 参数注入 | 全部走 zod schema |
| 路径穿越 | `src/shared/file-access/`、`file-names/` 统一校验；有 ast-grep 规则 |
| 重放攻击 | `mutation_receipts` + `request_id` + `caller_fingerprint` |
| 不可信输入 | 类型注释标注 `Untrusted`，使用点校验；安全边界强制写测试 |

---

## 5.10 本篇要点

1. **RPC 是主干，IPC 是桌面壳补丁**；判断标准是"别的客户端会不会用"。
2. 分发器把"权限、版本、特性等待、浏览器分流、幂等、错误映射"做成流水线，handler 只写业务。
3. 幂等不是"重试一次"，而是**带 payload 哈希与 pending/completed 状态的数据库回执**。
4. 兼容性靠"能力声明 + 独立版本号 + 老方法不存在时的显式降级"，而不是单一协议版本。
5. 600+ 方法的规模靠懒加载 + 生成式参数目录 + 结果类型映射维持可用性。

---

[← 上一篇：Runtime 运行时内核](./04-Runtime运行时内核.md) | [返回索引](./README.md) | [下一篇：终端与 PTY 子系统 →](./06-终端与PTY子系统.md)
