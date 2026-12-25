# 08 · UML 图

[← 运行方式](07-运行方式.md) | [返回索引](README.md) | [下一篇：扩展与二次开发 →](09-扩展与二次开发.md)

本页用 Mermaid 表达静态结构（组件、包依赖、类、数据模型）与动态行为（轮次时序、启动时序、Agent 状态、部署拓扑）。所有图都可在 GitHub / VS Code 直接渲染。

## 1. 组件图（Cordis 插件树视角）

```mermaid
flowchart TB
    subgraph L1["应用启动器层"]
        CLI["apps/cli<br/>dsh bin · args · profile-boot"]
        BOOT["packages/boot<br/>app-boot · cmdline · hmr · plugin-manager"]
        APPS["apps/web · apps/desktop · apps/desktop-host"]
    end

    subgraph L2["组合层（Profile / Bundle）"]
        PROF["Profile manifest<br/>dsh.profile.bundles"]
        BUNDLE["packages/bundle<br/>base · web-app · headless · acp-app · sdk-app · sdk-preset · sdk-minimal"]
        PATCH["层叠 patch<br/>bundle → profile → home → --patch"]
    end

    subgraph L3["能力层（Cordis 服务）"]
        CORE["core<br/>sessions · sessionData · tools · systemPrompt · agents · agentLoop · scope"]
        LLM["llm<br/>ctx.llm · DeepSeek 适配 · pi-ai 路由"]
        PERSIST["session + storage<br/>ctx.sessionPersistence · ctx.storage"]
        EXEC["fs · shell · terminal · subprocess · sandbox · lsp"]
        HUMAN["interaction · credentials<br/>approval · permission-presets · user-questions"]
        EXT["mcp · web · browser-use · computer-use · connector · subagent · jobs"]
        UI["client（82 个 UI 插件）· api · host · typert"]
    end

    subgraph L4["框架与运行时"]
        CORDIS["vendor/cordis<br/>Context · Service · fiber · Events"]
        NODE["Node 运行时<br/>node:sqlite · fs · child_process"]
    end

    CLI --> BOOT --> PROF --> BUNDLE --> PATCH
    APPS --> CLI
    BUNDLE --> CORE
    BUNDLE --> LLM
    BUNDLE --> PERSIST
    BUNDLE --> EXEC
    BUNDLE --> HUMAN
    BUNDLE --> EXT
    BUNDLE --> UI
    CORE --> CORDIS
    LLM --> CORDIS
    CORDIS --> NODE
```

## 2. 包依赖图

```mermaid
flowchart LR
    VENDOR["vendor/*<br/>cordis · cosmokit · schemastery<br/>loader · hmr · http · timer"]
    UTIL["packages/util（26）<br/>home-paths · atomic-write · values"]
    CORE["packages/core（11）"]
    KERNEL["session（25）· llm（10）<br/>storage（4）· typert（4）"]
    CAP["fs（9）· shell（10）· sandbox（4）<br/>interaction（6）· context（10）· compaction（5）"]
    PRODUCT["api（9）· host（12）· client（82）<br/>subagent（9）· mcp（4）· connector（9）"]
    BUNDLE["packages/bundle（7）"]
    APPS["apps（6）"]
    PY["python/sdk · python/sdk-runtime"]

    VENDOR --> UTIL --> CORE --> KERNEL --> CAP --> PRODUCT --> BUNDLE --> APPS
    BUNDLE --> PY
```

## 3. 类图（内核关键类型）

```mermaid
classDiagram
    direction LR

    class Service {
        <<cordis>>
        +Context ctx
        +constructor(ctx, key)
    }

    class SessionStore {
        <<interface>>
        +messageProjections
        +registerMessageProjection(p)
        +enter(session)
        +announce(session)
        +flush(session)
        +get(id)
        +list()
    }

    class SessionStoreImpl {
        +SessionStore plugin
    }

    class Session {
        <<interface>>
        +surface
        +header
        +id
        +seq
        +append(type, data, opts)
        +append(inputs)
        +readEvents(from, to)
        +deriveMessages()
        +toolHistory()
        +requestHeader()
        +requestContext()
    }

    class SessionDataService {
        <<abstract>>
        +create(id, meta)
        +restore(...)
    }

    class Agent {
        <<interface>>
        +id
        +session
        +model
        +inbox
        +status
        +ctx
        +cancel(cause, options)
        +whenIdle()
        +runMaintenance(task)
        +wake()
        +send(message, target, wakeup)
        +followup(message)
        +steer(message)
        +inject(message)
    }

    class AgentRegistry {
        +setFactory(factory)
        +create(options)
        +resume(options)
        +createFromData(data, options)
        +enter(agent)
        +announce(agent, source, signal)
        +get(id)
        +list()
        +turnBoundaryOf(session)
        +withInitiator(agent, op)
    }

    class AgentLoop {
        +Config maxParallelToolCalls
        +create(id, options, meta)
    }

    class ReactLoopAgent {
        -kick()
        -preStep(target, position)
        -turn()
        -step(decision)
        -prepareRequest()
        -buildRequest()
    }

    class ToolsService {
        +register(tool)
        +include(registry)
        +restrict(filter)
        +setRoot(registry)
        +guard(guard)
        +get(name, scope)
        +getAll(scope)
    }

    class ToolExecutionPipeline {
        +prepare(input)
        +dispatch(exec)
        +complete(exec, outcome)
        -finish(exec, result)
    }

    class SystemPrompt {
        +section(section)
        +context(context)
        +tools(provider)
        +variable(name, provider)
        +refreshContext(assembly, ctx)
        +getSectionOrder(name)
    }

    class LlmRuntime {
        +registerAdapter(providers, adapter)
        +listProviders()
        +listModels(provider)
        +resolveCallConfig(config, signal)
        +prepareCall(provider, model, signal)
        +stream(options)
    }

    class SessionPersistence {
        <<abstract>>
        +create(header, options)
        +open(id, access, options)
        +flush()
        +stat(id)
        +list()
        +capabilities()
        +reserveDeletion(id)
    }

    class JsonlPersistence
    class SqlitePersistence

    Service <|-- SessionStoreImpl
    Service <|-- AgentRegistry
    Service <|-- AgentLoop
    Service <|-- ToolsService
    Service <|-- SystemPrompt
    Service <|-- LlmRuntime
    Service <|-- SessionDataService
    Service <|-- SessionPersistence

    SessionStoreImpl ..|> SessionStore : implements
    SessionStoreImpl o-- Session : 持有活跃会话
    AgentRegistry o-- Agent : 注册活跃 agent
    AgentLoop ..|> Agent : 创建/驱动
    ReactLoopAgent ..|> Agent : 实现
    AgentLoop --> ReactLoopAgent : new
    Agent --> Session : 会话日志即真源
    Agent --> ToolExecutionPipeline : 通过 ctx.tools
    ToolsService --> ToolExecutionPipeline : execute()
    ToolsService ..> SystemPrompt : 供给工具 schema
    AgentLoop ..> SystemPrompt : 组装请求
    AgentLoop ..> LlmRuntime : prepareCall / stream
    SessionPersistence <|-- JsonlPersistence
    SessionPersistence <|-- SqlitePersistence
    SessionStoreImpl ..> SessionPersistence : 通过 session/event 落盘
```

> 说明：`Agent` 接口在 `core/agent/src/types.ts:16` 只有 `id`，其余成员由 `runtime-types.ts:226-315` 的 module augmentation 补齐；图中已合并展示。

## 4. 时序图：一次轮次（turn）

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户/UI
    participant A as "Agent (ReactLoopAgent)"
    participant L as AgentLoop
    participant S as "Session (事件日志)"
    participant P as SystemPrompt
    participant M as LlmRuntime
    participant T as ToolsService
    participant D as SessionPersistence

    U->>A: followup / steer / send
    A->>A: wake()
    A->>S: append('turn/start')
    A->>A: claim inbox(next-step)
    A->>P: 组装 sections + ToolStep schemas
    A->>A: agent/pre-step (waterfall)
    alt 被拒绝或首条为空
        A->>S: append('turn/end')
    else 接纳
        A->>S: append('step/start')
        A->>A: agent/request (waterfall) → prepareCall
        A->>S: append('system/message' 增量 / 重建)
        A->>S: append('user/message', surfaceOp:'append')
        A->>S: append('request/header' / 'request/context')
        A->>S: deriveMessages() 冻结历史
        A->>M: stream(options)（内部派发 llm/stream）
        M-->>A: agent/assistant-stream(start/chunk*)
        A->>A: agent/request-finish → keep | retry
        A->>S: append('assistant/message' 或 'assistant/attempt')
        loop 模型请求的每个工具
            A->>S: append('tool/call')
            A->>T: tools/pre-execute → tools/execute → tools/post-execute
            T-->>A: ToolExecutionResult
            A->>S: append('tool/result', surfaceOp)
        end
        A->>S: append('step/end')
        opt 还欠一次请求或新输入到达
            A->>A: 下一个 step
        end
        A->>A: agent/turn-stopping (serial)
        A->>S: append('turn/end')
    end
    S-->>D: session/event（提交后广播，缓冲异步）
    D-->>D: flush（按请求的持久化检查点）
```

## 5. 时序图：profile 启动

```mermaid
sequenceDiagram
    autonumber
    participant Sh as Shell
    participant Bin as apps/cli/bin.ts
    participant Args as args.ts
    participant PB as profile-boot.ts
    participant AB as boot/app-boot
    participant FS as Profile 目录
    participant Loader as vendor/loader
    participant Plugins as 插件 fiber

    Sh->>Bin: dsh web --port 8080
    Bin->>Args: parse(argv)
    Args-->>Bin: { profile:'web', patches:[], appArgs:['--port','8080'] }
    Bin->>PB: 动态导入 profile runner
    PB->>FS: 读取/初始化 manifest（dsh.profile.bundles）
    PB->>AB: 组装配置树
    AB->>AB: ① 各 bundle cordis.patch.yml
    AB->>AB: ② profile/cordis.patch.yml
    AB->>AB: ③ $DSH_HOME/cordis.patch.yml
    AB->>AB: ④ argv --patch（按顺序）
    AB-->>PB: 合并后的 entry list（后层覆盖前层）
    PB->>Loader: 启动根节点
    Loader->>Plugins: 按服务可用性激活插件（fiber）
    Plugins-->>Sh: 打印 URL 并打开浏览器（受 --no-open/SSH 影响）
```

## 6. 状态图：Agent 生命周期

```mermaid
stateDiagram-v2
    [*] --> Idle: create / resume 完成（agent/created 已发）
    Idle --> Running: followup / steer / send(wakeup=true) / wake（有输入）
    Running --> Running: 步骤推进（step 循环、工具执行、重试）
    Running --> Idle: 不再欠工作（turn/end，agent/status=idle）
    Running --> Idle: cancel(cause)（活动被中止）
    Idle --> Idle: runMaintenance(task)（维护任务，状态仍为 idle）
    Idle --> Disposed: dispose（agent/disposed）
    Running --> Disposed: dispose（先取消在线工作并等待结束）
    Disposed --> [*]

    note right of Running
        agent/paused 与 agent/resumed
        用于暂停/恢复（AgentPauseId）
    end note
```

## 7. ER 图：SQLite 会话库（Segment store v3）

```mermaid
flowchart TB
    SESSIONS["sessions 会话头<br/>session_key PK<br/>session_id UNIQUE<br/>header TEXT<br/>head_segment_id FK<br/>inherited_count<br/>生成列 created_at / cwd / parent_session / origin / agent_preset"]
    SEGMENTS["segments 段<br/>segment_id PK<br/>segment_uuid UNIQUE<br/>parent_id FK 指向 segments<br/>base_seq 在父段中的切点"]
    PATHS["segment_paths 祖先闭包<br/>segment_id PK<br/>member_id PK<br/>end_seq"]
    EVENTS["events 事件，追加式<br/>event_no PK<br/>segment_id FK<br/>seq / type / time<br/>surface_op / source_seqs<br/>ignorable / codec / data"]
    COLD["cold_segments 冷存归档<br/>segment_id PK 且 FK<br/>archive UNIQUE<br/>sha256 / bytes"]

    SESSIONS -->|head_segment_id| SEGMENTS
    SEGMENTS -->|parent_id 自引用| SEGMENTS
    SEGMENTS -->|包含事件| EVENTS
    SEGMENTS -->|祖先闭包| PATHS
    SEGMENTS -->|载荷搬入冷存| COLD
```

> 上图用 `flowchart` 表达 ER 结构（等价于实体-关系图，兼容性更好）。完整 `CREATE TABLE` 语句、索引、触发器与视图见 [05 · 数据模型与数据库结构](05-数据模型与数据库结构.md) §6。
> 约束补充：`segments.segment_uuid`、`sessions.session_id`、`cold_segments.archive` 为 UNIQUE；`events` 有 `UNIQUE(segment_id, seq)` 与索引 `events_by_type(segment_id, type, seq)`；`events.data` 实际类型为 `ANY`，行内按 `codec` 存 TEXT（0）或 BLOB（>0），`codec=254` 表示载荷已在冷存。

JSONL 后端与上述模型**逻辑等价**：`sessions` ↔ 文件首行 header；`events` ↔ 每行一条事件记录；"分段"体现为 fork 时共享的父日志前缀（JSONL 侧靠 `inheritedEventCount` + `session/end-seed` 表达，SQLite 侧靠 `segments`/`segment_paths` 表达）。

## 8. 部署图

```mermaid
flowchart TB
    subgraph Browser["浏览器"]
        FE["client 插件图<br/>ui-chat · ui-session · ui-settings …"]
    end

    subgraph Host["Host 进程（Node）"]
        WS["host/webserver<br/>HTTP + TLS"]
        AUTH["host/authentication-token|desktop"]
        GW["api/gateway<br/>Remote 控制器"]
        TYP["typert<br/>类型安全 Remote"]
        RT["dsh profile 运行时<br/>cordis 插件树"]
        DB["会话持久化<br/>JSONL / SQLite"]
    end

    subgraph Desktop["Electron 桌面"]
        DH["desktop-host<br/>私有 Host"]
        DS["$DSH_HOME/profiles/desktop"]
    end

    subgraph PyBox["Python 进程"]
        PY["deepseek_harness.SDK<br/>stdio JSON-RPC 客户端"]
    end

    subgraph Ext["外部"]
        LLM["DeepSeek / pi-ai 提供方"]
        MCP["MCP 服务器"]
        TOOLS["Bash / PTY / LSP / fs"]
        CONN["飞书 · 企微 · 钉钉 · Notion · Linear"]
    end

    FE <-->|WebSocket / RPC| WS
    WS --> AUTH --> GW --> TYP --> RT
    RT --> DB
    DH --> DS
    DH --> RT
    PY <-->|stdio 行分隔 JSON-RPC| RT
    RT --> LLM
    RT --> MCP
    RT --> TOOLS
    RT --> CONN
```

## 9. 数据流图（一次请求的记录与投影）

```mermaid
flowchart LR
    INPUT["用户输入 / inject / goal"] --> INBOX["Inbox<br/>next-turn · next-step"]
    INBOX --> STEP["ReactLoopAgent.step()"]
    STEP --> PROMPT["SystemPrompt 组装<br/>sections + tool schemas"]
    PROMPT --> LLM["LlmRuntime.stream()"]
    LLM --> AM["assistant/message<br/>（内嵌紧凑 stream）"]
    LLM -.失败/重试/取消.-> AA["assistant/attempt"]
    STEP --> TC["tool/call"]
    TC --> TR["tool/result"]
    AM --> LOG["Session 事件日志（append-only）"]
    AA --> LOG
    TC --> LOG
    TR --> LOG
    LOG --> SURFACE["有序 surface<br/>append / replace"]
    SURFACE --> DERIVE["deriveMessages()"]
    DERIVE --> NEXT["下一次请求的模型历史"]
    LOG --> PROJ["sessionProjections<br/>inbox · 轮次 · 模型选择 · 标题"]
    LOG --> PERSIST["SessionPersistence<br/>JSONL / SQLite"]
```

下一篇给出可操作的扩展指南。
