# 09 · 工作空间与 Git Worktree

[← 上一篇：数据库结构](./08-数据库结构.md) | [返回索引](./README.md) | [下一篇：渲染进程前端架构 →](./10-渲染进程前端架构.md)

---

## 9.1 模型：Project → Repo → Workspace(Worktree) → Pane

Orca 的"工作空间"不是抽象概念，而是有明确代码边界的四层结构：

```mermaid
flowchart TD
  P["Project（项目）<br/>可含多个 Git 仓库成员"] --> R1["Repo（仓库）<br/>git remote / 本地路径"]
  P --> R2["Repo（或 folder 成员）"]
  R1 --> W1["Worktree A<br/>独立分支 + 独立目录"]
  R1 --> W2["Worktree B"]
  R2 --> W3["Worktree C"]
  W1 --> T1["Tab"]
  T1 --> PA["Pane（终端/编辑器/浏览器）"]
```

| 概念 | 代码位置 | 说明 |
|---|---|---|
| Project | `src/shared/project/project-config-types.ts`、`src/main/projects/` | 逻辑分组，可聚合多个仓库（`ProjectMember`，`kind: 'git' \| 'folder'`） |
| Repo | `src/main/repositories/`、`src/main/workspaces/paths/` | 一个 Git 仓库或一个普通目录 |
| Worktree | `src/main/workspaces/` | Git worktree 或 folder workspace；**不是所有工作空间都是 worktree**（`AGENTS.md` 明确警告） |
| Pane | `src/shared/workspace-layout/stable-pane-id.ts` | 由 `tabId + leafId` 生成的稳定 `paneKey` |

`AGENTS.md` 的 "First Class Citizens" 列出了每次改动都必须考虑的四个维度，其中两条直接与工作空间相关：**跨平台** 与 **"不要假设每个工作空间都是 git worktree"**。

---

## 9.2 工作空间子模块

`src/main/workspaces/` 下按生命周期切片：

| 目录 | 职责 |
|---|---|
| `catalog/` | worktree 目录扫描（独立 worker）、变更失效、目录头补丁事件 |
| `creation/` | 创建 worktree / folder workspace、组文件夹 setup |
| `removal/` | 删除、归档前风险检查（未提交文件、未推送提交） |
| `cleanup/` | 清理策略（`workspace-cleanup-policy`）、按规则回收 |
| `sleep/` | 工作空间"睡眠/唤醒"（停终端但保留状态） |
| `space-analysis/` | 占用空间扫描（独立 worker） |
| `execution-host/` | 该工作空间在哪台机器上执行（本地 / SSH / WSL / 云 VM） |
| `linked-paths/` | 外部链接路径（符号链接/共享目录） |
| `paths/` | 路径解析与规范化（含 WSL UNC 转换） |

运行时层面的入口在 `runtime/workspaces/`：`creation/`、`managed-workspace-operations.ts`、`removal/`、`sleep/`、`catalog/`、`startup/workspace-activation.ts` 等，以 `OrcaRuntimeWithCreateManagedWorktree`、`OrcaRuntimeWithRemoveManagedWorktree`、`OrcaRuntimeWithSleepResolvedWorktreeTerminals` 等链接类形式挂到继承链。

---

## 9.3 `orca.yaml`：仓库级配置规范

`orca.yaml` 放在仓库根目录，是**可提交、可共享**的项目配置。解析器：`src/shared/workspace-setup/orca-yaml.ts`（带严格限额与诊断）。

### 9.3.1 顶层结构

```yaml
# 仓库自身根目录下的真实示例（本仓只用它跑 setup）
scripts:
  setup: |
    node config/scripts/development/setup/run-internal-dev-setup.mjs
    pnpm install
```

顶层键是**扁平**的（`orca-yaml-top-level-keys.ts` 明确列出解析器只认这 8 个键）：

| 字段 | 类型 | 作用 |
|---|---|---|
| `scripts.setup` | string | worktree 创建后执行 |
| `scripts.initialize` | string | 全新 checkout / 云端快照构建时执行 |
| `scripts.refresh` | string | 缓存的 checkout 移到更新提交时执行 |
| `scripts.archive` | string | worktree 归档前执行 |
| `setupAgentStartupPolicy` | `'start-immediately' \| 'wait-for-setup'` | Agent 是否等 setup 完再起 |
| `issueCommand` | string | 关联 GitHub Issue 的默认命令 |
| `defaultTabs` | `{title,color,command}[]` | 新 worktree 首次创建的标签页模板 |
| `commands` | `{name,command,description,port,icon}[]` | 命名的按需命令（test/lint/dev…） |
| `secrets` | `ProjectSecretDeclaration[]` | **只声明名字，不含值**（值在主机侧密钥绑定） |
| `environmentRecipes` | `OrcaVmRecipe[]` | 按工作空间的云 VM 环境配方 |
| `worktree` | `{ sharedDirectories?: string[], include?: string[] }` | 新 worktree 默认策略 |

> 解析后归一为内存类型 `OrcaHooks`（`orca-yaml-hook-types.ts`），其字段为 `scripts / setupAgentStartupPolicy / issueCommand / defaultTabs / commands / secrets / environmentRecipes / worktree`。注意**不要**写成 `hooks.scripts.setup`——YAML 里没有 `hooks` 这一层。

### 9.3.2 两个最实用的字段

**`worktree.sharedDirectories`** —— 把可重建的大目录（如 `node_modules`）在多个 worktree 间共享，而不是每个 worktree 复制一份安装。注释原文：

> Share large rebuildable directories such as node_modules across worktrees instead of copying installs.

**`worktree.include`** —— 把未跟踪但必需的文件（如 `.env.local`）复制进新 worktree。这解决了 Git worktree 的经典痛点：`.env` 不进版本库，新 worktree 就没有。

### 9.3.3 环境配方（`environmentRecipes`）

用于"按工作空间起一台云 VM"：

| 字段 | 说明 |
|---|---|
| `id` | 匹配 `^[a-z0-9][a-z0-9._-]{0,63}$` |
| `name` / `description` | 展示 |
| `create`（别名 `command`） | 创建脚本 |
| `checkoutMode` | `orca-worktree` 或 `provisioned-root` |
| `suspend` / `resume` / `destroy`（别名 `cleanup`） | 生命周期脚本 |
| `timeoutSeconds` | 单数字或按模式分组 |
| `passEnv` | 允许传给脚本的环境变量白名单；省略表示继承全部 |
| `destroyDisabled` | 禁止销毁 |

解析器有明确限额（`orca-yaml-file-limit.ts`）：字段长度、集合条目数、YAML 别名数量上限，并产出 `environmentRecipeDiagnostics` 作为**非致命**诊断。

### 9.3.4 路径安全

`normalizeSharedDirectories` 拒绝：绝对路径、Windows 盘符、`..`、`.`、空段、`.git`，并保留 `./` 不折叠（注释解释：Git 会报告折叠后的路径，折叠会导致比较失败、符号链接永远显示未跟踪）。这是一个非常具体的踩坑记录。

---

## 9.4 Setup 钩子的信任模型

自动执行仓库里的脚本 = 远程代码执行。Orca 的处理：

| 机制 | 说明 |
|---|---|
| 内容哈希审批 | `PersistedTrustedOrcaHookEntry` 记录 `contentHash`、`approvedAt`、`previousContentHashes`（切换分支时不必反复弹窗） |
| 分工策略 | `HookCommandSourcePolicy = 'shared-only' \| 'local-only' \| 'run-both'` |
| 运行策略 | `SetupRunPolicy = 'ask' \| 'run-by-default' \| 'skip-by-default'` |
| 哈希计算 | `src/shared/hashing/orca-hook-content-hash.ts` |

### 从其它生态导入 setup 脚本

`src/shared/workspace-setup/setup-script-import-*.ts` 支持把其它工具的配置转成 Orca setup：

| 来源 | 文件 |
|---|---|
| Dev Container | `setup-script-import-devcontainer.ts` |
| Conductor | `setup-script-import-conductor.ts` |
| Capy | `setup-script-import-capy.ts` |
| Cursor Environment | `setup-script-import-cursor-environment.ts` |
| Codex Environment | `setup-script-import-codex-environment.ts` |
| Copilot Setup Steps | `setup-script-import-copilot-setup-steps.ts` |

外加 `setup-script-package-manager-suggestion.ts`（根据 lockfile 推断包管理器）、`setup-script-shebang.ts`（识别解释器）、`setup-script-import-limits.ts`（防解析炸弹）。

这套"导入生态配置"的能力，是 Orca 降低迁移成本的关键产品化设计。

---

## 9.5 worktree 创建流程

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户/CLI/Agent
  participant RT as Runtime
  participant GH as Git
  participant FS as 文件系统
  participant T as 终端/Agent
  U->>RT: createManagedWorktree(repo, branch, base, host)
  RT->>RT: 解析项目配置（orca.yaml / host / default）
  RT->>GH: git worktree add（或 folder workspace 直接建目录）
  GH-->>RT: 新目录 + 分支
  RT->>FS: 复制 include 文件；建立 sharedDirectories 链接
  RT->>RT: 生成标签页（defaultTabs）
  RT->>RT: 安排 setup 脚本（按信任策略）
  RT->>T: 可选：立即启动 Agent（setupAgentStartupPolicy）
  RT-->>U: worktreeId + paneKey 布局
```

相关代码：`runtime/workspaces/creation/workspace-creation.ts`（`OrcaRuntimeWithCreateManagedWorktree`）、`runtime/group-folder-setup`、`runtime/terminal/layout/*`。

**执行位置**（`execution-host`）在创建时决定：本地 / SSH 主机 / WSL 发行版 / 云 VM。选远端时，后续终端与 Agent 都在那台机器上起，本机只做客户端。

---

## 9.6 睡眠、归档与空间回收

| 能力 | 实现 | 说明 |
|---|---|---|
| 睡眠 | `runtime/terminal/stop/worktree-terminal-sleep.ts` | 停掉该 worktree 的终端，保留布局与恢复记录（`worktree-sleep-resume-recording.ts`） |
| 唤醒 | `runtime/terminal/lifecycle/floating-session-liveness.ts` 等 | 重新拉起并恢复 Agent 会话 |
| 归档 | `shared/worktree/removal/archive-hook-removal-gate.ts` | 归档前跑 `archive` 钩子，并检查"有风险的本机文件"（`at-risk-local-files.ts`） |
| 空间回收 | `config/scripts/worktree-storage/reclaim-worktree-space.mjs`（`pnpm reclaim-space`）+ `workspaces/space-analysis/` | 扫描占用并回收 |
| COW 克隆 | `native/worktree-cow-clone/` | 用写时复制加速大仓库 worktree 创建 |

---

## 9.7 与编排的关系：worktree 是隔离单位

编排层派发 worker 时可指定 `--worktree`，即"这个 worker 在哪个隔离目录里干活"。这带来：

- **两个 Agent 不会同时改同一个工作副本**（除非用户显式让它们共用）。
- **失败可丢弃**：worker 失败时其 worktree 可整体清理或保留复查（`worker_terminal_resources` 记录残留资源）。
- **简报里的基线漂移提示**（`baseDrift`）依赖 worktree 相对 base 的落后提交数。

注意官方明确：worktree **不等于安全沙箱**——它不隔离数据库、端口和共享链接目录。共享 `node_modules` 的便利与"共享即耦合"的风险是同一枚硬币。

---

## 9.8 工作空间层的边界

| 它负责 | 它不负责 |
|---|---|
| 隔离分支、目录、终端标签 | 安全沙箱（进程/网络/文件系统级隔离） |
| 复用依赖与配置（共享目录、include 文件） | 保证 setup 脚本幂等或安全（只做信任审批） |
| 记录执行位置（本地/SSH/WSL/云） | 管理远端机器的系统状态 |
| 清理与回收策略 | 备份用户数据（profile 备份是另一套机制） |

---

[← 上一篇：数据库结构](./08-数据库结构.md) | [返回索引](./README.md) | [下一篇：渲染进程前端架构 →](./10-渲染进程前端架构.md)
