# DeepSeek Harness 逆源分析 · Code Wiki

本目录是对 GitHub 开源仓库 [`deepseek-ai/deepseek-harness`](https://github.com/deepseek-ai/deepseek-harness) 的**逆源分析（reverse-engineering analysis）**成果，产出一套结构化的中文 Code Wiki，覆盖项目整体架构、模块职责、关键类与函数、数据模型与数据库结构、依赖关系、运行方式与 UML 图。

## 分析快照

| 项 | 值 |
|---|---|
| 仓库 | `https://github.com/deepseek-ai/deepseek-harness` |
| 分析提交 | `e018ed8b99eca2bef24dcd5299146e4e9ab002c4`（2026-12-23，合并 release-vendor 0.4.0-alpha.1） |
| 根包版本 | `@deepseek-ai/dsh-root@0.4.0-alpha.1`（private monorepo） |
| 许可证 | MIT |
| 主语言 | TypeScript（Node.js 运行时） |
| 分析日期 | 2026-12-25 |
| 分析方法 | `git clone --depth 1` 本地浅克隆后精读源码与仓库内文档（`docs/`、各包 `README.zh.md`），不依赖二手资料 |

> 说明：下文所有代码路径均**相对仓库根目录**（例如 `packages/core/session/src/session.ts`）。行号对应上述提交。

## 仓库规模（实测）

| 指标 | 数值 | 统计方式 |
|---|---|---|
| pnpm workspace 包（`packages/*/*`） | 441 | `packages/<分组>/<包>/package.json` 计数 |
| `apps/` 下的应用包清单 | 27 个 `package.json`（6 个应用） | 递归统计 |
| `vendor/` 内置子模块包 | 18 | 递归统计 |
| 一级分组目录 | 55 | `packages/` 下的目录 |
| TS/TSX 文件 | 9,025 | `packages/ apps/ website/ scripts/`，排除 `node_modules`、`dist` |
| TS/TSX 代码行数 | 约 200 万行 | 按文件行数累加（估算值，含注释与空行） |
| Markdown 文档 | 1,123 篇（`docs/` 内） | 递归统计 |
| 检出文件总数 | 26,368 | `git clone` 输出 |

分组规模 Top：`client` 82、`experimental` 80、`util` 26、`session` 25、`host` 12、`core` 11、`llm` 10、`shell` 10、`context` 10。

## 文档地图

| 序号 | 文档 | 回答什么问题 |
|---|---|---|
| 01 | [项目概览](01-项目概览.md) | 这是什么项目？定位、发行形态、技术栈、顶层目录 |
| 02 | [整体架构](02-整体架构.md) | Cordis 微内核如何组织？Profile/Bundle 如何叠加？一次轮次如何跑完？ |
| 03 | [模块职责](03-模块职责.md) | 55 个分组 + 441 个包各自负责什么？模型可见的工具从哪来？ |
| 04 | [关键类与函数](04-关键类与函数.md) | 内核接口与实现类有哪些？签名、职责、所在文件 |
| 05 | [数据模型与数据库结构](05-数据模型与数据库结构.md) | 会话事件长什么样？落盘为什么是 JSONL？SQLite 表怎么建？ |
| 06 | [依赖关系](06-依赖关系.md) | workspace 如何分层？关键三方依赖与打补丁策略？ |
| 07 | [运行方式](07-运行方式.md) | 怎么装、怎么跑、CLI 有哪些命令、桌面/Python/Web 怎么发 |
| 08 | [UML 图](08-UML图.md) | 组件图、包依赖图、类图、时序图、状态图、部署图 |
| 09 | [扩展与二次开发](09-扩展与二次开发.md) | 加工具、加模型适配器、加插件包、换存储后端该动哪里 |
| 10 | [平台综述](./DeepSeek%20Harness综述.md) | DeepSeek Harness平台的综合概述 |


## 建议阅读路径

- **初次接触（30–60 分钟）**：01 → 02 → 03（只看 `core`/`session`/`llm`/`apps` 行）→ 08 的「组件图」「一次轮次的时序图」。
- **要改内核**：02（轮次流程、事件域、能力 seam）→ 04（Session / Agent / AgentLoop / Tools / LLM）→ 05（日志不变式）→ 09。
- **要做数据/运维**：05（磁盘布局、SQLite schema、迁移链）→ 07（运行、环境变量、关闭语义）。
- **要接自有模型或工具**：02（扩展点归属表）→ 09 → 04 对应包小节。

## 关键结论速览

1. **没有特权内核**。"一切皆插件"不是口号：模型适配器、工具注册表、会话日志、甚至 agent loop 本身都是 Cordis 插件，可从配置替换（`docs/architecture.zh.md`）。
2. **运行中的 `dsh` 是一棵按层叠加出来的插件树**：空根 → 组合包（bundle）patch → profile patch → home patch → 命令行 `--patch`，后层覆盖前层，每层只做"整行替换/插入"，不做深合并。
3. **会话日志是唯一真源**，遵循"模型可见即已记录"（model-visible implies logged）。上下文由 `deriveMessages()` 从有序 surface 投影而来，压缩用 `surfaceOp: replace` 遮蔽旧节点，而不是改写历史。
4. **持久化是可替换 seam**：抽象类 `SessionPersistence` 定义 `create/open/stat/list/flush/capabilities/reserveDeletion`；仓库自带 JSONL（默认、逐代际文件）与 SQLite（分段 Segment + 祖先路径表）两个后端。
5. **能力以 seam 三件套交付**：Service Definition（`ctx.<key>` 的 Cordis `Service`）+ Provider + Consumer。公开文档的能力图统计出 **141 个 `ctx.*` 服务**。
6. **多入口共用一套内核**：npm CLI（`web`/`headless`/`acp`/`sdk`/`sdk-minimal` profile）、Electron 桌面、Python SDK（stdio JSON-RPC，wheel 内置 `dsh --profile sdk`）。

## 与其它目录的关系

- `../收集/`：本项目早期任务产出的原始资料采集中文文档（外部资料整理），不含源码级结论。
- `../报告/`：面向决策者的《DeepSeek Harness 综述》Markdown/HTML。
- `./`（本目录）：面向工程师的源码级 Code Wiki，结论均可在上述提交的源码中复核。

## 复核方法

```sh
git clone --depth 1 https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
# 查看本 Wiki 引用的配置树
pnpm install
pnpm dsh --profile web --dump-config
```

文档中的图示使用 Mermaid，可在 GitHub、VS Code（Markdown Preview Mermaid Support）、Typora 等环境直接渲染。
