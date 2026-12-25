# 04 · Runtime 运行时内核

[← 上一篇：进程与总体架构](./03-进程与总体架构.md) | [返回索引](./README.md) | [下一篇：RPC 协议与 IPC 桥接 →](./05-RPC协议与IPC桥接.md)

---

## 4.1 入口与整体形态

Runtime 的唯一对外人格是 `OrcaRuntimeService`：

```
src/main/runtime/orca-runtime.ts   ← 19.8 KB，仅 363 行
```

它很短，因为绝大部分能力并不写在它身上，而写在**继承链**与**协作对象**里。

```ts
class OrcaRuntimeService extends OrcaRuntimeWithWindowOwnership {
  // 只放"必须最后确定"的东西：Bot 钩子、联邦邮件中继、侧边栏数据源、
  // 布局流、引用查询、窗口所有权、启动预热门控……
}
```

### 继承链规模

| 类型 | 数量 | 说明 |
|---|---|---|
| `OrcaRuntimeWith*`（链接类） | **134** | 每个类叠加一组相关能力，链条末端才是 `OrcaRuntimeService` |
| `Runtime*`（能力接缝/根类） | **30** | 提供抽象契约，如 `RuntimeTerminalNames`、`RuntimeFederationOperations`、`RuntimeWorkspaceCatalog` |

典型链条形态（可逐跳在源码中验证）：

```mermaid
flowchart TD
  S["OrcaRuntimeService<br/>orca-runtime.ts"]
  S --> W["OrcaRuntimeWithWindowOwnership<br/>window-ownership/"]
  W --> C["OrcaRuntimeWithClosedTabReopen"]
  C --> M["OrcaRuntimeWithMainSurfaces<br/>terminal/surface/main-surfaces-runtime.ts"]
  M --> G["OrcaRuntimeWithSyncWindowGraph"]
  G --> T["…（约 130 个链接类）…"]
  T --> P["OrcaRuntimeWithPtyController<br/>terminal/lifecycle/orca-runtime-pty-controller.ts"]
  P --> I["OrcaRuntimeWithGetRuntimeId<br/>workspaces/session-hosts/get-runtime-id.ts"]
  I --> F["RuntimeFederationOperations"]
  F --> SP["OrcaRuntimeWithSplitPaneInMain<br/>terminal/launch/terminal-split-in-main.ts"]
  SP --> K["RuntimeConstructionServices<br/>construction/"]
```

> 说明：上图为**代表性片段**，不代表精确的线性顺序（不同分支的实际接续顺序由各文件的 `extends` 决定）。要查真实顺序，从 `orca-runtime.ts` 的 `extends` 出发逐级跳转即可。

### 为什么要这么写

这是 TypeScript 里实现"多继承"的常用手法：用抽象类链把**互不相干的能力域**（工作空间创建、终端停止、布局应用、代理状态、问答、休眠唤醒…）拆到 134 个文件里，每文件 100~400 行，最后合成一个对象。

**收益**：每个能力域独立可读、可测；`this` 上天然共享全部依赖，无需层层传参。

**代价**：

- 类型推断链极长，`declare protected readonly xxxFn` 声明在 `runtime-construction.ts` 里成片出现（该文件开头有 100+ 行 `declare`）。
- 阅读时需要"顺着 extends 爬到根"才能知道某个 `this.xxx()` 从哪来。
- 已出现 `oxlint-disable typescript/no-unsafe-declaration-merging` 等抑制注释，说明类型系统已被推到边缘。
- 官方 `docs/ARCHITECTURE.md` 自己也提醒：**新行为应该放在 Runtime 持有的协作对象里，而不是再加一环继承**。这是作者对既有设计的自我修正。

---

## 4.2 构造与依赖注入

真正的装配点在 `src/main/runtime/construction/`：

| 文件 | 作用 |
|---|---|
| `runtime-construction.ts` | 定义 `OrcaRuntimeWithStateFields`（链上最后一环），把所有注入字段 `declare` 出来，并安装各类 Command Surface |
| `runtime-construction-dependencies.ts` | 全部构造依赖的类型定义（`RuntimeConstructionDependencies` / `Bindings`） |
| `runtime-construction-services.ts` | 装配出的服务集合 |
| `runtime-store-contract.ts` | Runtime 读取持久化状态的契约（设置、仓库、worktree 等） |
| `runtime-desktop-surface.ts` | 桌面壳才能提供的能力注入点（无 Electron 时为空实现） |
| `lazy-bot-runtime-hosts.ts` | Bot 子系统的懒加载宿主 |
| `runtime-identity-state.ts` | 身份/设置/自动化/联邦等核心字段声明 |

### "命令面"（Command Surface）模式

Runtime 不是一个巨型类写完所有方法，而是把**能力面**以原型挂载的方式装上去：

```ts
installRuntimeLinearCommandSurface(OrcaRuntimeServiceExport.prototype)
installRuntimeFileCommandSurface(...)
installRuntimeGitCommandSurface(...)
installRuntimeRepositoryCommandSurface(...)
installRuntimeReviewCommandSurface(...)
installRuntimeServiceCommandSurface(...)
installRuntimeSkillCommandSurface(...)
```

对应目录：`src/main/runtime/integrations/{linear,git,skill,automations,ai-vault}/`、`construction/runtime-*-command-surface.ts`。

```mermaid
classDiagram
  class OrcaRuntimeService
  class RuntimeCommandSurfaceHost {
    <<interface>>
  }
  class FileCommandSurface
  class GitCommandSurface
  class RepositoryCommandSurface
  class ReviewCommandSurface
  class LinearCommandSurface
  class SkillCommandSurface
  class ServiceCommandSurface

  OrcaRuntimeService ..|> RuntimeCommandSurfaceHost
  RuntimeCommandSurfaceHost <.. FileCommandSurface : 原型挂载
  RuntimeCommandSurfaceHost <.. GitCommandSurface
  RuntimeCommandSurfaceHost <.. RepositoryCommandSurface
  RuntimeCommandSurfaceHost <.. ReviewCommandSurface
  RuntimeCommandSurfaceHost <.. LinearCommandSurface
  RuntimeCommandSurfaceHost <.. SkillCommandSurface
  RuntimeCommandSurfaceHost <.. ServiceCommandSurface
```

这种"装饰式安装"让新增一个领域（例如 Linear）不需要改动继承链，只需：定义契约接口 → 实现方法 → `installXxxSurface(prototype)` → 在类型上 `interface OrcaRuntimeService extends RuntimeLinearCommandSurface {}`。

---

## 4.3 Runtime 持有的协作对象

`OrcaRuntimeService` 的构造函数与字段声明揭示出它的"器官"：

| 字段 | 类型/位置 | 职责 |
|---|---|---|
| `store` | `RuntimeStore`（持久化） | 设置、仓库、worktree、会话恢复等状态读写 |
| `terminalIdentity` | `terminal/identity/` | PTY↔pane 身份、引用计数、handle 触碰 |
| `workspaceLayoutStream` | `terminal/surface/workspace-layout-stream.ts` | 布局流（多窗口/手机/远程共享同一份布局事实） |
| `workspaceRows` / `pairedServerRows` / `sidebarInputsFeed` | `sidebar-inputs/` | 侧边栏数据源（可开关 `ORCA_SIDEBAR_INPUTS`） |
| `references` | `createLazyWorkspaceReferenceQueries` | 工作空间文件引用/搜索 |
| `_orchestrationDb` | `orchestration/db/orchestration-db.ts` | 编排账本（懒打开） |
| `peerMailRelay` | `orchestration/federation/peer-mail/lazy-peer-mail-relay.ts` | 与其他配对 Orca 的"邮件"中继 |
| `botSessions` / `botChatTreeIndex` / `bots` | `bots/` | Bot 会话与聊天树索引（懒加载） |
| `automation` | `runtime/automation` | 自动化（PR watch 等） |
| `agentLaunchRecordWarmup` | `construction/agent-launch-record-warmup-gate.ts` | 启动预热门控，避免首个 launch 打开 DB |
| `chatAvailability` | `LazyStructuredAgentAvailability` | 结构化 Agent 可用性（懒） |
| `repoIconDataUrls` | `sidebar-inputs/repo-icons/` | 给手机端画仓库图标（手机页不加载 https 图片） |
| `collapseWriteOrder` | `client/settings/` | 侧边栏折叠写入顺序保证 |

**观察到的原则**：凡是"可能拖慢启动"的东西统统 `Lazy*` / `peek` / `getIfAvailable`。注释里反复出现"数据库可以在 runtime 构造过程中被打开"这类考虑。

---

## 4.4 生命周期关键节点

| 阶段 | 代码 | 行为 |
|---|---|---|
| 构造 | `OrcaRuntimeService.constructor` | 注册工作树扫描失效器、发布设置/视图变更事件、装配 Bot 宿主、同步 PR 刷新节奏、挂窗口所有权 |
| 启动预热完成 | `noteAgentLaunchStartupSettled()` | 启动 PR 监听（仅重试），标记启动已结算 |
| 首个客户端就绪 | `noteAgentLaunchClientReady()` | 提前预热 Agent 启动记录库 |
| 终端输出 | `onPtyData`（链上 `pty-output-ingestion.ts`） | 写入 headless VT 状态、标题追踪、Agent 状态推断、转发给窗口 |
| 终端退出 | `onPtyExit`（`pty-exit-lifecycle.ts`） | 校验"是否真的退出"、结算相关 wait、通知编排层 worker 观测 |
| 客户端断开 | `onClientDisconnected` | 释放长轮询、订阅、渲染序列化器 |
| 退出前 | `isFrozenForQuit()` | 冻结布局写入，避免退出时写坏状态 |
| 恢复 | `continueRestoredWorkerMail(db)` | 重启后把未消费的 worker 邮件继续投递、恢复 Bot 群组 |

---

## 4.5 Runtime 与"三张表"的关系

Runtime 不直接写 SQL，而是通过 `OrchestrationDb`（原型方法挂载的对象）：

```mermaid
classDiagram
  class OrcaRuntimeService
  class OrchestrationDb {
    +db: Database
    +open(path)
    +close()
    +createTask()
    +claimTaskForStart()
    +completeDispatch()
    +failDispatch()
    +promoteReadyTasks()
    +transitionLifecycle()
  }
  class RunsStore
  class TasksStore
  class DispatchStore
  class WorkerStore
  class MessagesStore
  class GatesStore

  OrcaRuntimeService --> OrchestrationDb : 持有（懒打开）
  OrchestrationDb *-- RunsStore
  OrchestrationDb *-- TasksStore
  OrchestrationDb *-- DispatchStore
  OrchestrationDb *-- WorkerStore
  OrchestrationDb *-- MessagesStore
  OrchestrationDb *-- GatesStore
```

`OrchestrationDb` 本身只是 `OrchestrationDbCore`（打开数据库 + 装触发器 + 监听器）+ `attachOrchestrationDbMethods`（把 `db/tasks/*`、`db/dispatch-context/*`、`db/messages/*` 等几十个模块的函数 `Object.assign` 到原型上）拼接而成。这是本项目第二次大规模使用"原型挂载"技巧。

详见 [08-数据库结构](./08-数据库结构.md)。

---

## 4.6 事件与推送模型

Runtime 不是被动的 RPC 服务器，它会主动向客户端推事件：

| 事件源 | 机制 | 消费者 |
|---|---|---|
| 布局变更 | `WorkspaceLayoutStream` + `emitClientEvent` | 桌面窗口、手机、其它 Orca |
| 设置变更 | `publishSettingsChanges` | 渲染进程 store |
| 工作空间视图变更 | `publishWorkspaceViewChanges` | 侧边栏 |
| Agent 状态 | `onTerminalAgentStatus` / `structuredAgentStatusSink` | 状态栏、通知、手机推送 |
| Worker 状态 | `OrchestrationDb.workerStatusListener` | Bot 聊天树、Activity 面板 |
| Agent 提问 | `startQuestionReconciler` + `notifyAgentQuestionLazy` | Chat UI、手机"需要你" |
| CLI 更新/Codex 历史体积 | `announceAgentCliUpdatesFinished` 等 | 设置页 |

推送都走 `emitClientEvent(event)`，由 RPC 传输层决定投给哪些连接（窗口 key、手机 device、配对桌面）。这也是为什么 Runtime 在无窗口（`orcad`）时用 `HEADLESS_RUNTIME_WINDOW_ID` 作为伪窗口 id。

---

## 4.7 一个"反直觉"的设计：Runtime 不知道自己是不是桌面

`src/main/runtime/` 严禁 import Electron，因此所有桌面能力通过**注入的空实现**提供：

- `getRuntimeDesktopSurface()` —— 例如 `encodeRepoIconPng`；在 `orcad` 中可能抛错或返回 null。
- `notifier` / `windowNotifierFor(worktreeId)` —— 向具体窗口发通知；headless 时为 `undefined`，调用方必须判空。
- `authoritativeWindowId` —— 哪个窗口拥有布局权威；headless 用伪 id。

好处：`orcad` 与桌面共享 100% 业务代码。坏处：几乎每个跨端能力都要写 `?.` 与"没有窗口时怎么办"的分支，代码里大量 `hasAuthoritativeWindow()` 判断即为代价。

---

## 4.8 阅读建议

如果你要改 Runtime 的某块逻辑，按下面顺序定位：

1. 先看是否有对应 **RPC 方法**：`src/main/runtime/rpc/methods/<domain>/`。方法实现通常只有几行，指向真正的服务函数。
2. 再看该域的服务实现：`src/main/runtime/<domain>/`。
3. 若涉及状态持久化：看 `src/main/persistence/`（profile/settings）或 `orchestration/db/`（编排）。
4. 若涉及终端：看 `src/main/runtime/terminal/` 与 `src/main/ipc/pty/`。
5. 只有在确实需要"新的一环"时才加 `OrcaRuntimeWith*` 类——官方明确建议优先做成协作对象。

---

[← 上一篇：进程与总体架构](./03-进程与总体架构.md) | [返回索引](./README.md) | [下一篇：RPC 协议与 IPC 桥接 →](./05-RPC协议与IPC桥接.md)
