# 14 · UML 图集

[← 上一篇：依赖关系与工程约束](./13-依赖关系与工程约束.md) | [返回索引](./README.md) | [下一篇：逆向分析结论 →](./15-逆向分析结论.md)

> 本篇把所有结构图集中呈现，便于整体把握。图基于源码静态关系绘制，非逐行精确（尤其类图做了简化）。

---

## 14.1 组件图（C4 风格）

```mermaid
flowchart TB
  subgraph client["客户端层"]
    UI["Renderer<br/>React 19 + zustand"]
    WEB["Web 客户端<br/>web-preload-api"]
    CLID["CLI<br/>orca"]
    MOB["Mobile<br/>React Native"]
  end

  subgraph bridge["桥接层"]
    PRE["Preload<br/>107 个命名空间"]
    RPC["RPC 传输<br/>socket / WebSocket / MessagePort"]
  end

  subgraph runtime["Runtime 控制面"]
    SVC["OrcaRuntimeService"]
    REG["RPC 方法注册表<br/>43 域 / 673 文件"]
    DISP["RpcDispatcher"]
    ORCH["编排子系统<br/>Run/Task/Dispatch/Worker"]
    WS["工作空间<br/>Repo/Worktree/Setup"]
    AG["智能体接入<br/>Claude/Codex/ACP/Hooks"]
    SIDE["侧边栏数据源"]
  end

  subgraph exec["执行层"]
    CTL["PtyController"]
    DAEMON["Terminal Daemon"]
    PTYH["Rust PTY Host"]
    AGENT["Agent CLI 进程"]
  end

  subgraph store["状态层"]
    ODB[("编排库 SQLite")]
    JDB[("会话日志 SQLite")]
    PDB[("Profile/Settings")]
  end

  UI --> PRE --> RPC --> DISP
  WEB --> RPC
  CLID --> RPC
  MOB --> RPC
  DISP --> REG --> SVC
  SVC --> ORCH
  SVC --> WS
  SVC --> AG
  SVC --> SIDE
  SVC --> CTL --> DAEMON --> PTYH --> AGENT
  ORCH --> ODB
  AG --> JDB
  SVC --> PDB
```

---

## 14.2 部署图

```mermaid
flowchart TB
  subgraph deviceA["本机（开发者电脑）"]
    E1["Electron main<br/>（默认托管 Runtime）"]
    E2["Renderer 进程"]
    E3["Backend 子进程"]
    E4["Terminal daemon<br/>（detached）"]
    E5["orca-terminal-host<br/>（Rust）"]
    E6["SQLite 文件组"]
    E1 --- E2
    E1 -.-> E3
    E1 --> E4 --> E5
    E1 --- E6
  end

  subgraph deviceB["远程服务器 / SSH 主机"]
    O1["orcad（Node）"]
    O2["daemon"]
    O3["PTY Host"]
    O4[("远端 SQLite")]
    O1 --> O2 --> O3
    O1 --- O4
  end

  subgraph cloud["云端（可选）"]
    R1["Relay Cell"]
    R2["Relay Director"]
    R3["Push 网关"]
    R2 --> R1
  end

  P1["手机"]
  E1 -- "WebSocket 直连 / 经 Relay" --> O1
  E1 -- "出站 WS" --> R1
  P1 -- "出站 WS" --> R1
  E1 -- "加密挑战" --> R3
  R3 -- "APNs / FCM" --> P1
```

---

## 14.3 Runtime 类图（简化）

```mermaid
classDiagram
  class OrcaRuntimeService
  class OrcaRuntimeWithWindowOwnership
  class OrcaRuntimeWithMainSurfaces
  class OrcaRuntimeWithPtyController
  class OrcaRuntimeWithCreateManagedWorktree
  class OrcaRuntimeWithStopTerminalsForWorktree
  class OrcaRuntimeWithStateFields
  class RuntimeConstructionServices
  class OrchestrationDb
  class RuntimeStore
  class WorkspaceLayoutStream
  class TerminalIdentity
  class LazyPeerMailRelay

  OrcaRuntimeService --|> OrcaRuntimeWithWindowOwnership
  OrcaRuntimeWithWindowOwnership --|> OrcaRuntimeWithMainSurfaces
  OrcaRuntimeWithMainSurfaces --|> OrcaRuntimeWithStateFields
  OrcaRuntimeWithStateFields --|> OrcaRuntimeWithCreateManagedWorktree
  OrcaRuntimeWithCreateManagedWorktree --|> OrcaRuntimeWithStopTerminalsForWorktree
  OrcaRuntimeWithStopTerminalsForWorktree --|> OrcaRuntimeWithPtyController
  OrcaRuntimeWithPtyController --|> RuntimeConstructionServices

  OrcaRuntimeService *-- OrchestrationDb
  OrcaRuntimeService *-- RuntimeStore
  OrcaRuntimeService *-- WorkspaceLayoutStream
  OrcaRuntimeService *-- TerminalIdentity
  OrcaRuntimeService *-- LazyPeerMailRelay
```

> 实际继承链共 **134** 个 `OrcaRuntimeWith*` 类，此处仅示意拓扑形态：能力域逐层叠加，末端才是服务类。

---

## 14.4 编排对象类图

```mermaid
classDiagram
  class Run {
    +id
    +objective
    +coordinator_handle
    +consumer_generation
  }
  class Task {
    +id
    +run_id
    +spec
    +deps
    +status
    +result
  }
  class DispatchContext {
    +id
    +task_id
    +status
    +failure_count
    +depth
    +retry_of_dispatch_id
    +capability_hash
    +consumer_generation
  }
  class WorkerDispatch {
    +dispatch_id
    +state
    +stage
    +worktree_id
    +agent_terminal_handle
    +residual_resources
  }
  class DecisionGate {
    +id
    +task_id
    +question
    +options
    +status
    +resolution
  }
  class WorkerTerminalResource {
    +id
    +owner_dispatch_id
    +ownership_state
    +release_state
    +terminal_handle
  }

  Run "1" --> "0..*" Task
  Task "1" --> "0..*" DispatchContext
  DispatchContext "1" --> "1" WorkerDispatch
  Task "1" --> "0..*" DecisionGate
  DispatchContext "1" --> "0..1" WorkerTerminalResource
```

---

## 14.5 编排状态机（Task / Dispatch / Worker）

```mermaid
stateDiagram-v2
  state "Task 状态" as T {
    [*] --> pending
    pending --> ready : deps 全部完成
    ready --> dispatched : claim 通过
    dispatched --> completed : 结算成功
    dispatched --> ready : 本次执行失败（未熔断）
    dispatched --> failed : 熔断 / 人工
    dispatched --> blocked : 外部条件
    blocked --> ready : 解除
  }

  state "Dispatch 状态" as D {
    [*] --> dpending
    dpending --> ddispatched
    dpending --> dcompleted
    dpending --> dfailed
    dpending --> dcircuit
    ddispatched --> dcompleted
    ddispatched --> dfailed
    ddispatched --> dcircuit
    dcompleted --> dcompleted
    dfailed --> dfailed
    dcircuit --> dcircuit
  }

  state "Worker 状态" as W {
    [*] --> starting
    starting --> ready
    starting --> start_unknown
    starting --> wfailed
    ready --> succeeded
    ready --> wfailed
    ready --> stopping
    stopping --> stopped
    stopping --> stop_unknown
    stop_unknown --> ready
    stop_unknown --> stopped
    stopping --> abandoned
  }
```

---

## 14.6 时序图：终端输入端到端

```mermaid
sequenceDiagram
  autonumber
  actor U as 用户
  participant R as Renderer(xterm)
  participant P as Preload
  participant C as PtyController
  participant D as Daemon
  participant H as Rust PTY Host
  participant S as Shell/Agent

  U->>R: 键盘输入
  R->>P: pty:write(handle, data)
  P->>C: IPC invoke
  C->>C: 解析 handle → PTY，插件钩子
  C->>D: write(sessionId, bytes)
  D->>H: CMD_WRITE 帧
  H->>S: write(master)
  S-->>H: 输出
  H-->>D: EVT_DATA
  D-->>C: 批处理流
  C-->>R: pty:data
  R-->>U: 渲染
```

---

## 14.7 时序图：RPC 调用（含幂等）

```mermaid
sequenceDiagram
  autonumber
  participant CL as 客户端（窗口/CLI/手机）
  participant SRV as RPC Server
  participant DS as RpcDispatcher
  participant MR as mutation_receipts
  participant HD as Handler

  CL->>SRV: { id, method, params, authToken }
  SRV->>DS: dispatch(request)
  DS->>DS: admit（token / caller / 方法存在 / 传输）
  DS->>DS: lazy 加载方法组 + 特性等待
  alt 已有回执
    DS->>MR: 查询 (caller_fingerprint, request_id)
    MR-->>DS: completed + receipt
    DS-->>CL: 直接返回历史结果
  else 首次执行
    DS->>MR: 写入 pending（含 payload_hash）
    DS->>HD: handler(params, ctx)
    HD-->>DS: result
    DS->>MR: 更新 completed + receipt
    DS-->>CL: { ok: true, result, _meta }
  end
```

---

## 14.8 时序图：Worker 派发到结算

```mermaid
sequenceDiagram
  autonumber
  participant CO as 协调者 Agent
  participant RT as Runtime 编排层
  participant DB as SQLite
  participant WT as Worktree/终端
  participant WK as Worker Agent

  CO->>RT: task-create（含 deps）
  RT->>DB: INSERT tasks（SQL 判定 ready/pending）
  CO->>RT: worker-start --task --retry-of
  RT->>DB: claimTaskForStart（事务内）
  alt 有未决门禁/熔断/非最新尝试
    DB-->>RT: 拒绝原因
    RT-->>CO: task_not_startable（含修复建议）
  else 通过
    RT->>DB: 写 dispatch_contexts + worker_dispatches
    RT->>WT: 建 worktree + 起终端
    RT->>WK: 投递简报（Preamble）
    WK-->>RT: worker_done --outcome succeeded
    RT->>DB: completeDispatch（SAVEPOINT）
    RT->>DB: promoteReadyTasks（同事务）
    RT-->>CO: 结果邮件
  end
```

---

## 14.9 活动图：worktree 创建 + setup

```mermaid
flowchart TD
  A["创建请求（repo/branch/base/host）"] --> B{"执行位置?"}
  B -- 本地 --> C["git worktree add"]
  B -- SSH/WSL/云 --> D["远端准备目录/VM"]
  C --> E["复制 include 文件"]
  D --> E
  E --> F["建立 sharedDirectories 链接"]
  F --> G["生成 defaultTabs"]
  G --> H{"orca.yaml 有 setup?"}
  H -- 是 --> I{"内容哈希已审批?"}
  I -- 否 --> J["请求用户批准"]
  I -- 是 --> K["执行 setup 脚本"]
  J --> K
  H -- 否 --> L["跳过"]
  K --> M{"setupAgentStartupPolicy"}
  L --> M
  M -- start-immediately --> N["启动 Agent"]
  M -- wait-for-setup --> O["等 setup 完成后启动"]
  N --> P["返回 worktreeId + 布局"]
  O --> P
```

---

## 14.10 ER 图（编排库核心）

```mermaid
erDiagram
  RUNS ||--o{ TASKS : "run_id"
  TASKS ||--o{ DISPATCH_CONTEXTS : "task_id"
  DISPATCH_CONTEXTS ||--|| WORKER_DISPATCHES : "dispatch_id"
  TASKS ||--o{ DECISION_GATES : "task_id"
  RUNS ||--o{ MESSAGES : "run_id"
  RUNS ||--o{ DELIVERIES : "run_id"
  RUNS ||--o{ RUN_COORDINATOR_HANDLES : "run_id"
  DISPATCH_CONTEXTS ||--o{ WORKER_TERMINAL_RESOURCES : "owner_dispatch_id"
  DISPATCH_CONTEXTS ||--o{ ATTEMPT_OBSERVATION_FACTS : "dispatch_id"
  DISPATCH_CONTEXTS ||--o{ FEDERATED_DISPATCHES : "dispatch_id(远端)"
  DISPATCH_CONTEXTS ||--o{ REMOTE_DISPATCH_ATTACHMENTS : "dispatch_id(联邦)"

  RUNS {
    TEXT id PK
    TEXT objective
    TEXT coordinator_handle
  }
  TASKS {
    TEXT id PK
    TEXT status
    TEXT deps
  }
  DISPATCH_CONTEXTS {
    TEXT id PK
    TEXT status
    INTEGER failure_count
  }
  WORKER_DISPATCHES {
    TEXT dispatch_id PK
    TEXT state
  }
  MESSAGES {
    INTEGER sequence PK
    TEXT type
  }
  DELIVERIES {
    TEXT id PK
    TEXT status
  }
```

---

## 14.11 协作图：一次窗口启动的参与者

```mermaid
flowchart LR
  M["main/index.ts"] --> PF["preflight<br/>单实例/缓存/卸载"]
  PF --> RD["main-process-ready"]
  RD --> RS["OrcaRuntimeService 构造"]
  RS --> DB["打开编排库<br/>(懒)"]
  RS --> DM["确保 daemon 运行"]
  RD --> W["openMainWindow"]
  W --> PL["preload 注入 window.api"]
  PL --> RE["renderer 挂载"]
  RE --> HY["拉取初始状态<br/>repos/worktrees/settings"]
  HY --> EV["订阅 client events"]
```

---

[← 上一篇：依赖关系与工程约束](./13-依赖关系与工程约束.md) | [返回索引](./README.md) | [下一篇：逆向分析结论 →](./15-逆向分析结论.md)
