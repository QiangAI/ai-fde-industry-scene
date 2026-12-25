# Orca Code Wiki

> 对开源项目 **Orca**（`https://github.com/stablyai/orca`）的逆向源码分析文档集。
> 全部内容基于真实源码静态阅读产出，不引用二手转述；官方 `docs/ARCHITECTURE.md` 仅用于交叉验证。

---

## 一、被分析对象

| 项目 | 内容 |
|---|---|
| 仓库 | `https://github.com/stablyai/orca` |
| 分析快照 | `main` 分支，commit `0238103dd7081b12ecc7444232db0868478f6b0f` |
| 快照时间 | 2026-12-25 10:17:57 +0800 |
| 版本号 | `package.json` 中 `version = 1.4.214` |
| 许可证 | MIT |
| 产品定位 | "Next-gen IDE for parallel agentic development"（面向并行智能体开发的下一代 IDE / ADE） |
| 主技术栈 | Electron 45 + React 19 + TypeScript + node:sqlite + node-pty + Rust PTY Host |

> 说明：该项目迭代极快（分支名中出现 `1.4.175-release`、`1.4.214` 等多个版本线），本文所有结论均限定在上述提交。若你在更晚的提交上阅读，请以源码为准。

---

## 二、文档导航

| 序号 | 文档 | 内容 | 适合读者 |
|---|---|---|---|
| 00 | [README.md](./README.md) | 索引、阅读路线、术语表、统计口径 | 全部 |
| 01 | [01-项目概览.md](./01-项目概览.md) | 产品形态、技术栈、仓库布局、规模 | 全部 |
| 02 | [02-运行方式与构建体系.md](./02-运行方式与构建体系.md) | 环境要求、dev/build/test/package、多入口构建、运行矩阵 | 开发者 / 运维 |
| 03 | [03-进程与总体架构.md](./03-进程与总体架构.md) | 进程模型、分层架构、端到端数据流 | 架构师 |
| 04 | [04-Runtime运行时内核.md](./04-Runtime运行时内核.md) | `OrcaRuntimeService`、134 层继承链、构造与协作对象 | 核心开发者 |
| 05 | [05-RPC协议与IPC桥接.md](./05-RPC协议与IPC桥接.md) | 协议信封、分发流程、方法注册、幂等回执、IPC 桥 | 集成开发者 |
| 06 | [06-终端与PTY子系统.md](./06-终端与PTY子系统.md) | PTY 控制器、daemon、Rust PTY Host、协议与流控 | 终端方向 |
| 07 | [07-多智能体编排.md](./07-多智能体编排.md) | Run/Task/Dispatch/Worker 三状态机、门禁、熔断、消息投递 | 智能体平台开发者 |
| 08 | [08-数据库结构.md](./08-数据库结构.md) | SQLite 全景、43 张编排表逐列说明、索引/触发器/PRAGMA/迁移 | 后端 / DBA |
| 09 | [09-工作空间与Git-Worktree.md](./09-工作空间与Git-Worktree.md) | Repo/Worktree 模型、`orca.yaml` 规范、Setup 钩子、远程执行目标 | 平台开发者 |
| 10 | [10-渲染进程前端架构.md](./10-渲染进程前端架构.md) | 启动链、组件域、zustand store 规约、渲染性能约束 | 前端开发者 |
| 11 | [11-智能体接入与扩展生态.md](./11-智能体接入与扩展生态.md) | Claude/Codex/ACP 三种会话形态、Skills、Plugins、Bots、Automations | 扩展开发 |
| 12 | [12-远程访问与移动端.md](./12-远程访问与移动端.md) | orcad、SSH、WSL、配对与 E2EE、Relay、移动端 | 远程/移动方向 |
| 13 | [13-依赖关系与工程约束.md](./13-依赖关系与工程约束.md) | 依赖分层、内部包、静态检查与 ratchet、测试策略 | 工程效能 |
| 14 | [14-UML图集.md](./14-UML图集.md) | 组件图、部署图、类图、状态机图、时序图、ER 图 | 全部 |
| 15 | [15-逆向分析结论.md](./15-逆向分析结论.md) | 架构模式总结、亮点、代价、可迁移经验、风险清单 | 架构决策者 |

---

## 三、推荐阅读路线

**路线 A：只想快速理解它是什么**
`01` → `03` → `15`

**路线 B：要改 Runtime / 编排逻辑（核心贡献者）**
`03` → `04` → `05` → `07` → `08` → `14`

**路线 C：要做前端 / 插件扩展**
`01` → `05` → `10` → `11`

**路线 D：要复刻"多智能体编排账本"这一套设计**
`07` → `08` → `15`（重点看第七、八章的失败语义与事务纪律）

**路线 E：要部署或对接远程执行**
`02` → `06` → `09` → `12`

---

## 四、代码规模统计（本快照，含测试代码）

| 目录 | 含义 | `.ts/.tsx/.js/.mjs` 文件数 | 代码行数 |
|---|---|---|---|
| `src/main` | Electron 主进程 / Runtime / daemon / 各类后台服务 | 20,889 | 3,025,860 |
| `src/renderer` | React 渲染进程 UI 与状态层 | 16,563 | 2,501,084 |
| `src/shared` | 跨进程共享类型与纯逻辑 | 6,065 | 589,283 |
| `src/cli` | 命令行（`orca`） | 890 | 104,804 |
| `src/preload` | `window.api` 桥 | 294 | 26,662 |
| `src/packages` | 内部 workspace 包（process-host 等） | 49 | 4,998 |
| `src/wsl-guest` | WSL 内 guest 脚本 | 59 | 7,840 |
| `mobile` | React Native 手机端 | 4,628 | — |
| `config` | 构建/检查/发布脚本（794 个 JS/TS 文件） | 794 | — |
| `native` | Rust / Swift / C++ 原生助手（25 个子项目） | 103 | — |
| `cloud` | Relay / Push 独立 pnpm workspace | 403 | — |

其他关键计数：

| 指标 | 数量 |
|---|---|
| 单元/集成测试文件（`*.test.ts`） | 8,101 |
| Playwright E2E 用例（`tests/**/*.spec.ts`） | 39 |
| RPC 方法模块文件 | 673 |
| RPC 方法域（`runtime/rpc/methods/*`） | 43 |
| CLI 命令 spec 文件 | 77 |
| `preload` API 命名空间 | 107 |
| `OrcaRuntimeWith*` 链接类 | 134 |
| `Runtime*` 根类（能力接缝） | 30 |
| 编排库建表脚本中的表 | 43 |
| 渲染进程组件目录 | 102 |
| daemon 协议版本 | 75 |

> 口径提示：以上为 PowerShell 递归统计 `src` 全量源码（排除 `node_modules`、`out`、`dist`），包含测试文件与夹具，因此显著高于"业务代码"实际体量。

---

## 五、术语表

理解 Orca 的关键在于分清下面这些词——它们在本项目中都有严格的代码含义。

| 术语 | 代码位置 | 含义 |
|---|---|---|
| Runtime | `src/main/runtime/` | 一台机器上的"能力宿主"：项目、工作空间、终端、智能体、编排账本都归它管，对外只讲一套 RPC |
| `OrcaRuntimeService` | `src/main/runtime/orca-runtime.ts` | Runtime 的具体实现类，继承链末端 |
| `orcad` | `src/main/orcad/` | 不带 Electron 的同一套 Runtime，用于远程服务器 / SSH 主机 / WSL |
| Daemon | `src/main/daemon/` | 终端守护进程，脱离主进程运行，App 重启后终端会话仍在 |
| PTY Host | `native/orca-terminal-host/` | Rust 写的"只负责 PTY 句柄和子进程"的瘦宿主 |
| Pane | `src/shared/workspace-layout/` | 界面上一个终端/编辑器格子，有稳定 `paneKey`，跨重启可复用 |
| Worktree | `src/main/workspaces/` | 一个 Git worktree（或 folder workspace），是并行任务的工作目录单位 |
| Run | `runs` 表 | 一次编排命名空间，绑定一个协调者（coordinator），只做通信归属 |
| Task | `tasks` 表 | 一件工作及其依赖图，状态 `pending/ready/dispatched/completed/failed/blocked` |
| Dispatch | `dispatch_contexts` 表 | 一次"逻辑执行尝试"，回答"谁负责、还有没有完成权" |
| Worker | `worker_dispatches` 表 | 一次真实的进程启停与资源占用，状态含 `start_unknown`/`stop_unknown` |
| Bot | `src/main/bots/` | Slack / Linear / GitHub 里的对话入口，背后跑本机 Claude Code / Codex |
| Skill | `skills/`、`src/cli/skills/` | 给智能体读的操作指南（Markdown），运行时按版本下发 |
| Recipe | `orca.yaml#environmentRecipes` | 云 VM 环境的 create/suspend/resume/destroy 脚本集合 |

---

## 六、分析方法与可信度

1. **一手来源**：全部结论来自克隆到本地的源码（shallow clone，`--depth 1`）。
2. **交叉验证**：仓库自带 `docs/ARCHITECTURE.md`、`AGENTS.md`、各子目录 `README.md` 用于确认作者意图；本 Wiki 不复制其文字，只做结构化重述与补充。
3. **可复核**：每篇文档都给出源码路径；路径均相对仓库根目录，可直接 `Ctrl+P` 跳转。
4. **不确定处标注**：凡属推断，使用"推测 / 从代码形态看"等措辞；凡属事实，给出文件与行为描述。

---

## 七、原始资料目录（同项目内）

- `../收集/`：Orca 官方文档、社区文章、案例的中文整理（17 篇，编号 00–16）
- `../报告/orca综述报告.html`：面向 FDE 与制造业落地的综述报告
- `../orca结构.md`：本次逆向分析任务书

---

## 八、任务要求覆盖对照

| 任务书要求 | 对应文档 | 具体位置 |
|---|---|---|
| 项目整体架构 | [03](./03-进程与总体架构.md) | 进程模型、四层职责、端到端数据流 |
| 主要模块职责 | [03](./03-进程与总体架构.md)、[11](./11-智能体接入与扩展生态.md)、[12](./12-远程访问与移动端.md) | 目录职责表、能力模块表 |
| 关键类与函数说明 | [04](./04-Runtime运行时内核.md)、[05](./05-RPC协议与IPC桥接.md)、[06](./06-终端与PTY子系统.md)、[07](./07-多智能体编排.md) | `OrcaRuntimeService`、`RpcDispatcher`、`PtyController`、`claimTaskForStart`、`completeDispatch`/`failDispatch`、`transitionLifecycleWithDb` |
| 数据库结构 | [08](./08-数据库结构.md) | 43 张编排表、核心表逐列、索引/触发器/PRAGMA/迁移 |
| 依赖关系 | [13](./13-依赖关系与工程约束.md) | 进程间依赖方向、运行时依赖清单、内部包 |
| 项目运行方式 | [02](./02-运行方式与构建体系.md) | 6 种运行形态、环境要求、dev/build/test、环境变量 |
| 项目 UML 图 | [14](./14-UML图集.md) | 组件图、部署图、类图、状态机图、时序图、ER 图、活动图 |
| 中文编写 | 全部文档 | — |

---

*文档版本：v1.0（对应 Orca 1.4.214 / commit 0238103）*
