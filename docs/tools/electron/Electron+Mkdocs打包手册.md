# Electron + MkDocs 打包手册

> 把 MkDocs 构建出的 `site` 静态站点，封装成可在 Windows 上双击运行的桌面程序（`Electron-Mkdocs.exe`）。
> 本手册按真实执行过程编写，每一步都给出**工作目录、操作指令、指令解释、执行截图与结果说明**。

| 项目 | 内容 |
| --- | --- |
| 项目路径 | `F:\14Electron` |
| 站点名称 | 大模型与智能体（MkDocs + Material 主题） |
| 操作系统 | Windows 10.0.26300（x64） |
| Python | 3.13.16 |
| MkDocs | 1.6.1，mkdocs-material 9.8.3 |
| Node.js / npm | v26.13.0 / 11.20.0 |
| Electron | 45.8.2 |
| 最终产物 | `F:\14Electron\dist\Electron-Mkdocs-win32-x64\Electron-Mkdocs.exe` |
| 编写日期 | 2026-12-25 |

---

## 目录

1. [阅读指南与工作目录基线](#一阅读指南与工作目录基线)
2. [任务一：环境与项目认知](#任务一环境与项目认知)
3. [任务二：构建 MkDocs 站点](#任务二构建-mkdocs-站点)
4. [任务三：创建 Electron 桌面工程](#任务三创建-electron-桌面工程)
5. [任务四：安装依赖并验证开发模式](#任务四安装依赖并验证开发模式)
6. [任务五：打包为 Windows 可执行文件](#任务五打包为-windows-可执行文件)
7. [任务六：验证与分发打包产物](#任务六验证与分发打包产物)
8. [任务总结](#任务总结)
9. [附录](#附录)

---

# 一、阅读指南与工作目录基线

## 0.1 手册的使用方式

- 手册共 6 个任务，任务之间**严格串行**：前一个任务的产物就是后一个任务的输入。
- 每个任务都按同一套结构编写：**工作目录 → 操作流程图 → 分步骤指令与解释 → 执行截图 → 工作目录变化**。
- 所有指令均在 **PowerShell 5.1** 中执行，路径统一以 `F:\14Electron` 为基准，请勿使用相对路径跳转，以免工作目录错乱。

## 0.2 任务开始前的工作目录（基线）

任务开始前，`F:\14Electron` 只是一个**纯 MkDocs 项目**，没有任何 Node 或 Electron 相关文件：

```text
F:\14Electron\
├─ mkdocs.yml                 # MkDocs 站点配置（站点名、Material 主题、导航 nav、Mermaid 扩展）
├─ 任务.md                     # 本次任务说明
└─ docs\                      # Markdown 源文档目录（41 个 .md）
   ├─ index.md                # 站点首页
   ├─ books\                  # 人工智能技术：llms / agents / agent_pattern / workbuddy / sdd
   ├─ scenes\                 # FDE 应用场景：职业教育 / 电力设备 / 软件与信息 / 医药与医疗设备 / 汽车与零配件
   └─ tools\                  # FDE 工具与框架：orca / dsh
```

各目录/文件的作用：

| 路径 | 作用 | 本任务中是否会被改动 |
| --- | --- | --- |
| `mkdocs.yml` | 站点配置：站点名、主题、导航、Markdown 扩展 | 否（只读取与说明） |
| `docs\` | Markdown 源文档，MkDocs 的输入 | 否 |
| `site\` | `mkdocs build` 的输出目录 | **是（任务二新建）** |
| `desktop\` | Electron 桌面壳工程 | **是（任务三新建）** |
| `dist\` | 打包输出目录 | **是（任务五新建）** |
| `images\` | 本手册使用的截图与流程图 | **是（交付物）** |

## 0.3 六个任务一览

| 任务 | 目标 | 主要输入 | 主要产出 | 对应截图 |
| --- | --- | --- | --- | --- |
| 任务一 | 环境与项目认知 | `mkdocs.yml`、`docs\` | 可用环境清单 | `step-01-env.png` |
| 任务二 | 构建静态站点 | `docs\` 源文档 | `site\`（42 个 HTML） | `step-02-build.png`、`step-03-site.png` |
| 任务三 | 创建桌面工程 | `site\` | `desktop\`（`main.js` 等） | `step-04-project.png` |
| 任务四 | 安装依赖并验证 | `desktop\` | 可运行的桌面窗口 | `step-05-npm.png`、`step-08-app-dev.png` |
| 任务五 | 打包为可执行文件 | Electron 运行时 + `site\` | `dist\Electron-Mkdocs-win32-x64\` | `step-06-package.png`、`step-07-dist.png` |
| 任务六 | 验证与分发 | `dist\` | 绿色版应用目录 | `step-09-app-packaged.png` |

## 0.4 全流程总览图

![全流程总览：从 MkDocs 源码到 Windows 可执行文件](images/flow-00-overview.svg)

上图说明了三条关键数据流：

1. **文档流**：`docs\` + `mkdocs.yml` → `site\`（静态站点）。
2. **宿主流**：`node_modules\electron\dist`（Electron 运行时）被复制进输出目录，充当"浏览器 + 外壳"。
3. **合流**：`site\` 被放进 `resources\site`，`main.js` 通过自定义协议 `app://site/` 把它当成本地网站加载，最终得到 `Electron-Mkdocs.exe`。

---

# 任务一：环境与项目认知

## 1.1 工作目录

- **工作目录路径**：`F:\14Electron`（项目根目录）
- **工作目录结构**：与 [0.2 节](#02-任务开始前的工作目录基线) 完全一致，本任务**只读**，不新增任何文件。

```text
F:\14Electron\
├─ mkdocs.yml
├─ 任务.md
└─ docs\
```

## 1.2 操作流程图

![任务一 操作流程](images/flow-01-env.svg)

流程说明：

| 步骤 | 操作 | 目的 |
| --- | --- | --- |
| 1 | 打开 PowerShell 并 `cd F:\14Electron` | 锁定工作目录，后续所有相对路径才有意义 |
| 2 | 核对 Python 与 MkDocs 版本 | 确认 `mkdocs` 命令可用，且版本为 1.6.x |
| 3 | 核对 Material 主题 | 站点用了 `theme.name: material`，缺主题会构建失败 |
| 4 | 核对 Node 与 npm 版本 | Electron 需要 Node 18 以上，本机为 v26.13.0 |
| 5 | 记录项目结构现状 | 确认"起点"：此时还没有 `site\` 与 `desktop\` |

## 1.3 步骤 1：打开 PowerShell 并进入工作目录

```powershell
cd F:\14Electron
Get-Location
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `cd F:\14Electron` | 切换工作目录 | 用**绝对路径**切换，避免因起始目录不同导致后续指令找不到 `mkdocs.yml` |
| `Get-Location` | 显示当前目录 | 用于自检，输出应为 `F:\14Electron` |

## 1.4 步骤 2：核对 Python、MkDocs 与 Material 主题

```powershell
python --version
python -m mkdocs --version
python -m pip show mkdocs-material | Select-String "^Version"
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `python --version` | 查看 Python 版本 | 本项目要求 3.9+，实测为 3.13.16 |
| `python -m mkdocs --version` | 查看 MkDocs 版本 | 用 `-m` 方式调用，可避免 PATH 中存在多个 Python 时找错解释器 |
| `python -m pip show mkdocs-material` | 查看主题包信息 | 配置里 `theme.name: material` 依赖此包，实测 9.8.3 |
| `Select-String "^Version"` | 只保留版本行 | 让输出更干净，便于截图与核对 |

执行效果：

![环境版本检查结果](images/step-01-env.png)

## 1.5 步骤 3：核对 Node 与 npm

```powershell
node --version
npm --version
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `node --version` | 查看 Node 版本 | Electron 45 需要 Node 18+，实测 `v26.13.0` |
| `npm --version` | 查看 npm 版本 | 用于安装 `electron`，实测 `11.20.0` |

## 1.6 步骤 4：确认项目关键文件

```powershell
Get-ChildItem
Test-Path mkdocs.yml
Test-Path docs
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `Get-ChildItem` | 列出当前目录内容 | 预期只看到 `docs`、`mkdocs.yml`、`任务.md` |
| `Test-Path mkdocs.yml` | 校验配置文件存在 | 返回 `True` 才说明当前目录是 MkDocs 项目根目录 |
| `Test-Path docs` | 校验源文档目录存在 | 返回 `True` 才说明文档目录结构正确 |

`mkdocs.yml` 中与本任务强相关的四项配置（**只读不改**）：

| 配置项 | 取值 | 对打包的影响 |
| --- | --- | --- |
| `site_name` | `大模型与智能体` | 生成的页面标题与页眉名称 |
| `theme.name` | `material` | 页面样式、搜索框、明暗模式来源 |
| `markdown_extensions.pymdownx.superfences` | 启用 Mermaid | 站点内的 Mermaid 图由页面内 JS 渲染，需 `app://` 协议支持脚本执行 |
| `nav` | 多级导航 | 决定左侧导航栏结构与 `site\` 内的目录层级 |

## 1.7 本任务完成后：工作目录变化

**变化：无。** 本任务全部是只读检查。

```text
F:\14Electron\
├─ mkdocs.yml      （未变动）
├─ 任务.md          （未变动）
└─ docs\           （未变动）
```

> 结论：环境齐备（Python 3.13.16 / MkDocs 1.6.1 / Material 9.8.3 / Node 26.13.0 / npm 11.20.0），可以进入构建环节。

---

# 任务二：构建 MkDocs 站点

## 2.1 工作目录

- **工作目录路径**：`F:\14Electron`（**必须是项目根目录**，因为 `mkdocs.yml` 在此）
- **执行前结构**：只有 `docs\` 源文档，**没有** `site\`。

```text
F:\14Electron\
├─ mkdocs.yml
├─ 任务.md
└─ docs\
```

## 2.2 操作流程图

![任务二 操作流程](images/flow-02-build.svg)

流程说明：

| 步骤 | 操作 | 目的 |
| --- | --- | --- |
| 1 | 检查 `mkdocs.yml` | 确认站点名、主题、导航没有破坏性改动 |
| 2 | `python -m mkdocs build` | 把 `docs\` 渲染为静态 HTML |
| 3 | 读取构建日志 | 用 `INFO` 行确认输出目录与耗时 |
| 4 | 检查 `site\` 结构 | 确认 `assets`、`books`、`search` 等目录齐备 |
| 5 | 打开 `site\index.html` | 确认站点在浏览器里能独立显示 |

## 2.3 步骤 1：确认站点配置可以构建

```powershell
Get-Content mkdocs.yml -TotalCount 20
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `Get-Content mkdocs.yml -TotalCount 20` | 查看前 20 行配置 | 快速确认 `site_name`、`theme`、`markdown_extensions` 未被误改 |

## 2.4 步骤 2：执行构建

```powershell
python -m mkdocs build
```

| 指令 | 参数 | 作用与说明 |
| --- | --- | --- |
| `python -m mkdocs` | `-m mkdocs` | 以模块方式调用 MkDocs，等价于 `mkdocs` 命令，但更稳 |
| | `build` | 子命令：把 `docs\` 构建到 `site\`（由 `mkdocs.yml` 的 `site_dir` 决定，默认 `site`） |

> ⚠️ **重要**：本项目**不要**加 `--strict`。
> 站点 `docs\tools\dsh\` 下存在 21 条指向 `../收集/...` 的死链，严格模式会把 WARNING 升级为错误并中断构建（实测 `Aborted with 20 warnings in strict mode!`）。
> 正确做法：用默认模式构建，并在手册与文档维护中单独修复死链。

为了截图清晰，实际执行时用 `Select-String` 过滤出三行关键日志：

```powershell
python -m mkdocs build 2>&1 | Select-String 'Cleaning site|Building documentation|Documentation built'
(python -m mkdocs build 2>&1 | Select-String 'WARNING').Count
Get-ChildItem site | Select-Object -ExpandProperty Name
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `2>&1` | 合并错误流 | MkDocs 的日志走标准错误，合并后才能被管道筛选 |
| `Select-String 'Cleaning site\|Building documentation\|Documentation built'` | 只保留关键 `INFO` 行 | 便于截图展示"构建成功"的三个标志 |
| `( ... ).Count` | 统计告警条数 | 实测 21 条，全部为死链告警，不影响产物 |
| `Get-ChildItem site` | 列出产物根目录 | 确认 `assets`、`books`、`index.html` 等已生成 |

执行效果：

![构建站点与产物根目录](images/step-02-build.png)

日志逐行解释：

| 日志 | 含义 |
| --- | --- |
| `INFO - Cleaning site directory` | 先清空旧的 `site\`，避免残留过期页面 |
| `INFO - Building documentation to directory: F:\14Electron\site` | 输出目录确认 |
| `INFO - Documentation built in 2.07 seconds` | 构建成功及耗时 |
| `21`（WARNING 计数） | 死链告警数量，**不阻断**构建 |

## 2.5 步骤 3：检查 `site\` 目录结构

```powershell
Get-ChildItem site -Directory | Select-Object -ExpandProperty Name
Get-ChildItem site\assets -Directory -Recurse | Select-Object -ExpandProperty FullName
Get-ChildItem site\books -Directory | Select-Object -ExpandProperty Name
"HTML 页面: " + (Get-ChildItem site -Recurse -Filter *.html).Count + " 个"
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| 第 1 条 | 列出产物根目录的子目录 | 预期 `assets`、`books`、`scenes`、`search`、`tools` |
| 第 2 条 | 递归列出 `assets` 子目录 | `images`、`javascripts`、`stylesheets` 等静态资源 |
| 第 3 条 | 列出 `books` 子目录 | 对应导航中的"人工智能技术"分支 |
| 第 4 条 | 统计 HTML 页面数 | 实测 42 个（含 `404.html`） |

执行效果：

![site 目录结构](images/step-03-site.png)

`site\` 结构与含义：

| 路径 | 内容 | 说明 |
| --- | --- | --- |
| `site\index.html` | 首页 | 应用启动时加载的入口页 |
| `site\404.html` | 404 页 | Material 主题生成 |
| `site\assets\stylesheets\*.css` | 主题样式 | 页面配色、导航、明暗模式 |
| `site\assets\javascripts\*.js` | 页面脚本 | 搜索、导航展开、代码复制 |
| `site\search\search_index.json` | 搜索索引 | **必须能通过 fetch 访问**，否则搜索框不可用 |
| `site\books\`、`site\scenes\`、`site\tools\` | 各栏目页面 | 与 `nav` 一一对应 |
| `site\sitemap.xml` | 站点地图 | 对桌面应用无影响 |

## 2.6 步骤 4：验证站点可独立打开

```powershell
Start-Process site\index.html
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `Start-Process site\index.html` | 用默认浏览器打开首页 | 能正常显示即说明产物完整；关闭页面即可 |

> 注意：用 `file://` 直接打开时，**搜索框不可用**（浏览器禁止 `file://` 下 fetch 本地 JSON）。
> 这正是任务三要用自定义协议 `app://` 托管站点、而不是直接 `loadFile()` 的原因。

## 2.7 本任务完成后：工作目录变化

**变化：新增 `site\` 目录（42 个 HTML、100 个文件）。**

```text
F:\14Electron\
├─ mkdocs.yml
├─ 任务.md
├─ docs\                     （未变动）
└─ site\                     ← 新增：MkDocs 构建产物
   ├─ index.html
   ├─ 404.html
   ├─ sitemap.xml
   ├─ assets\   ├─ books\   ├─ scenes\   ├─ search\   └─ tools\
```

---

# 任务三：创建 Electron 桌面工程

## 3.1 工作目录

- **工作目录路径**：`F:\14Electron\desktop`（本任务新建）
- **上级目录**：`F:\14Electron`（`site\` 与 `desktop\` 平级，便于 `main.js` 用 `../site` 定位站点）

## 3.2 操作流程图

![任务三 操作流程](images/flow-03-project.svg)

流程说明：

| 步骤 | 操作 | 目的 |
| --- | --- | --- |
| 1 | 新建 `desktop\` 子目录 | 把桌面壳工程与 MkDocs 工程隔离 |
| 2 | 编写 `package.json` | 声明入口 `main.js`、启动脚本、Electron 依赖 |
| 3 | 编写 `main.js` | 注册 `app://` 协议、创建窗口与菜单 |
| 4 | 准备图标 | `build\icon.png`（窗口图标）、`build\icon.ico`（exe 图标素材） |
| 5 | 检查工程结构 | 确认三个部分齐备后再装依赖 |

## 3.3 步骤 1：新建桌面工程目录

```powershell
cd F:\14Electron
New-Item -ItemType Directory -Path desktop -Force
cd desktop
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `New-Item -ItemType Directory -Path desktop -Force` | 新建目录 | `-Force` 表示已存在也不报错 |
| `cd desktop` | 进入工程目录 | 后续 `npm` 指令都要求在此目录执行 |

## 3.4 步骤 2：编写 `package.json`

`F:\14Electron\desktop\package.json` 完整内容：

```json
{
  "name": "electron-mkdocs",
  "productName": "Electron-Mkdocs",
  "version": "1.0.0",
  "description": "把 MkDocs 构建出的 site 静态站点封装为 Windows 桌面应用",
  "main": "main.js",
  "author": "百千维人工智能教育",
  "license": "MIT",
  "private": true,
  "scripts": {
    "start": "electron .",
    "package": "powershell -ExecutionPolicy Bypass -File build/package.ps1"
  },
  "devDependencies": {
    "electron": "45.8.2"
  }
}
```

字段解释：

| 字段 | 取值 | 作用 |
| --- | --- | --- |
| `name` | `electron-mkdocs` | 包名，同时决定应用数据目录名 |
| `productName` | `Electron-Mkdocs` | 显示名 |
| `version` | `1.0.0` | 版本号 |
| `main` | `main.js` | **Electron 主进程入口**，缺此项应用无法启动 |
| `scripts.start` | `electron .` | 开发模式：用当前目录作为应用启动 |
| `scripts.package` | `powershell ... build/package.ps1` | 打包：调用任务五的打包脚本 |
| `devDependencies.electron` | `45.8.2` | **锁定版本**，保证团队环境一致 |

## 3.5 步骤 3：编写 `main.js`（核心）

`main.js` 解决三个问题：**站点怎么加载、路径怎么定位、窗口怎么呈现**。

### 3.5.1 关键片段一：定位站点根目录

```javascript
const SITE_ROOT = [
  path.join(process.resourcesPath, 'site'),
  path.join(__dirname, '..', 'site')
].find((dir) => existsSync(path.join(dir, 'index.html')));
```

| 代码 | 作用 | 说明 |
| --- | --- | --- |
| `process.resourcesPath` | 打包后的 `resources` 目录 | 打包产物中站点位于 `resources\site` |
| `__dirname + '..\\site'` | 开发模式下的站点目录 | 开发时站点在 `F:\14Electron\site` |
| `.find(...existsSync(index.html))` | 取第一个真实存在的目录 | 开发/打包两种布局自动适配，避免依赖 `app.isPackaged` 判断失误 |

### 3.5.2 关键片段二：注册 `app://` 协议

```javascript
protocol.registerSchemesAsPrivileged([
  { scheme: 'app', privileges: { standard: true, secure: true, supportFetchAPI: true, corsEnabled: true, stream: true } }
]);
```

| 特权 | 作用 | 不加会怎样 |
| --- | --- | --- |
| `standard: true` | 视为标准协议（有 host、可解析相对路径） | 相对链接、`new URL()` 解析异常 |
| `secure: true` | 视为安全上下文 | 代码块"复制"按钮（Clipboard API）失效 |
| `supportFetchAPI: true` | 允许 `fetch()` 访问 | **搜索功能失效**（`search_index.json` 拉不到） |
| `corsEnabled: true` | 允许跨源语义 | 部分资源被拦截 |

### 3.5.3 关键片段三：把 URL 映射为文件并返回正确 MIME

```javascript
protocol.handle('app', async (request) => {
  let filePath = resolveSiteFile(request.url);
  if (!filePath) {
    return new Response('403 Forbidden', { status: 403 });
  }
  const stat = await fs.stat(filePath);
  if (stat.isDirectory()) {
    filePath = path.join(filePath, 'index.html');
  }
  const data = await fs.readFile(filePath);
  const mime = MIME_TYPES[path.extname(filePath).toLowerCase()] || 'application/octet-stream';
  return new Response(data, { status: 200, headers: { 'content-type': mime } });
});
```

| 处理 | 作用 | 说明 |
| --- | --- | --- |
| 目录补 `index.html` | 支持 `app://site/books/llms/` 这类目录式链接 | MkDocs 默认生成目录式 URL |
| 显式 MIME 表 | 保证 CSS/JS/JSON/SVG 被正确解析 | 缺 MIME 会导致样式丢失、搜索结果解析失败 |
| `../` 越权校验 | 只有站点目录内的文件可被读取 | 防止通过协议读取磁盘任意文件 |

### 3.5.4 关键片段四：窗口与安全设置

```javascript
const win = new BrowserWindow({
  width: 1360, height: 900, minWidth: 960, minHeight: 600,
  title: '大模型与智能体',
  icon: path.join(__dirname, 'build', 'icon.png'),
  show: false,
  webPreferences: { contextIsolation: true, nodeIntegration: false, sandbox: true, spellcheck: false }
});
win.once('ready-to-show', () => win.show());
win.loadURL('app://site/');
```

| 配置 | 取值 | 作用 |
| --- | --- | --- |
| `show: false` + `ready-to-show` | — | 等页面渲染完成再显示，避免白屏闪烁 |
| `contextIsolation` | `true` | 渲染进程与 Node 隔离 |
| `nodeIntegration` | `false` | 页面禁止直接使用 Node API（站点是纯静态页，无需 Node） |
| `sandbox` | `true` | 启用沙箱 |
| `loadURL('app://site/')` | — | **不用** `loadFile()`，从而让 `fetch` 与搜索可用 |

## 3.6 步骤 4：准备应用图标

```powershell
Get-ChildItem build
```

| 文件 | 用途 | 说明 |
| --- | --- | --- |
| `build\icon.png` | `BrowserWindow.icon` | 窗口标题栏与任务栏图标 |
| `build\icon.ico` | 可执行文件图标素材 | 后续用 rcedit 等工具写进 exe 时使用 |
| `build\package.ps1` | 打包脚本 | 任务五编写 |

## 3.7 步骤 5：检查工程结构

```powershell
cd F:\14Electron\desktop
Get-ChildItem | Select-Object Mode, Length, Name
Get-ChildItem build | Select-Object Length, Name
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `Get-ChildItem` | 查看工程根目录 | 此时应有 `build\`、`main.js`、`package.json` |
| `Get-ChildItem build` | 查看资源目录 | 应看到 `icon.ico`、`icon.png` |

执行效果：

![Electron 工程结构](images/step-04-project.png)

> 截图中的 `node_modules` 与 `package-lock.json` 是任务四安装依赖后才出现的，属正常现象。

## 3.8 本任务完成后：工作目录变化

**变化：新增 `desktop\` 工程目录。**

```text
F:\14Electron\
├─ mkdocs.yml
├─ docs\
├─ site\                       （任务二产物，未变动）
└─ desktop\                    ← 新增
   ├─ main.js                  主进程：app:// 协议 + 窗口 + 菜单
   ├─ package.json             工程清单与脚本
   └─ build\
      ├─ icon.png              窗口图标
      ├─ icon.ico              exe 图标素材
      └─ package.ps1           打包脚本（任务五编写）
```

---

# 任务四：安装依赖并验证开发模式

## 4.1 工作目录

- **工作目录路径**：`F:\14Electron\desktop`
- **依赖落点**：`F:\14Electron\desktop\node_modules\electron\dist`（Electron 运行时，打包时将被复制）

## 4.2 操作流程图

![任务四 操作流程](images/flow-04-dev.svg)

流程说明：

| 步骤 | 操作 | 目的 |
| --- | --- | --- |
| 1 | `npm install` | 安装 `electron@45.8.2` |
| 2 | `npm ls --depth=0`、`npx electron --version` | 确认版本与可执行文件就位 |
| 3 | `npm start` | 启动桌面窗口，验证站点加载 |
| 4 | 人工核对界面 | 导航、正文、目录、搜索框、配色 |
| 5 | 异常排查 | 对照 4.6 节排查表定位问题 |

## 4.3 步骤 1：安装依赖

```powershell
cd F:\14Electron\desktop
npm install
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `npm install` | 按 `package.json` 安装依赖 | 首次会生成 `package-lock.json` 与 `node_modules\` |
| （可选）`npm ci` | 严格按锁文件安装 | 团队成员复现环境时优先用 `npm ci` |

执行效果：

![安装依赖与版本确认](images/step-05-npm.png)

| 输出 | 含义 |
| --- | --- |
| `up to date in 257ms` | 依赖已是最新（首次安装会显示 `added N packages`） |
| `electron-mkdocs@1.0.0` + `electron@45.8.2` | 依赖树正确 |
| `v45.8.2` | Electron 可执行文件可用 |

> 若 `npx electron --version` 报 `Electron failed to install correctly`，说明 Electron 运行时二进制未下载成功，请按 [附录 A](#附录-a网络受限时手动安装-electron-运行时) 手动补齐。

## 4.4 步骤 2：确认依赖与版本

```powershell
npm ls --depth=0
npx electron --version
Test-Path node_modules\electron\dist\electron.exe
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `npm ls --depth=0` | 列出直接依赖 | 只应看到 `electron@45.8.2` |
| `npx electron --version` | 打印 Electron 版本 | 输出 `v45.8.2` 表示运行时可用 |
| `Test-Path ...electron.exe` | 校验二进制文件 | 返回 `True` 才能继续打包 |

## 4.5 步骤 3：启动开发模式并核对界面

```powershell
npm start
```

| 指令 | 等价写法 | 作用 |
| --- | --- | --- |
| `npm start` | `npx electron .` | 用 `desktop` 作为应用目录启动，Electron 读取 `package.json` 的 `main` |

执行效果：

![开发模式下的桌面窗口](images/step-08-app-dev.png)

界面核对清单：

| 检查项 | 期望表现 | 对应实现 |
| --- | --- | --- |
| 窗口标题 | `大模型与智能体` | `BrowserWindow.title` + 页面 `<title>` |
| 顶部导航 | 站点名 + 搜索框 + 明暗切换 | Material 主题，资源由 `app://` 提供 |
| 左侧导航 | 首页 / 人工智能技术 / FDE 应用场景 / FDE 工具与框架 | `mkdocs.yml` 的 `nav` |
| 正文 | 标题、列表、代码块样式正常 | `assets\stylesheets` 正确返回（MIME 生效） |
| 右侧目录 | "目录 / 技术主题 / 应用场景 / FDE 资料" | 页面内 TOC |
| 搜索 | 点击搜索框可弹出输入层 | `supportFetchAPI` + `search_index.json` |

## 4.6 步骤 4：常见异常排查

| 现象 | 可能原因 | 处理办法 |
| --- | --- | --- |
| 页面显示 `404 Not Found: index.html` | `SITE_ROOT` 定位错误 | 检查 `resources\site` 与 `..\site` 中是否真的有 `index.html` |
| 页面只有文字没有样式 | MIME 表缺失或路径错误 | 检查 `MIME_TYPES` 是否覆盖 `.css`/`.js` |
| 搜索框点击无结果 | 未注册 `supportFetchAPI` 或未用 `app://` | 改用 `loadURL('app://site/')`，不要用 `loadFile()` |
| 代码块"复制"按钮无反应 | 协议不是安全上下文 | `privileges.secure: true` |
| 中文显示为方块 | 系统缺少中文字体 | 安装微软雅黑等字体（离线环境下不会加载 Google Fonts） |
| 窗口一闪而过 | 主进程异常退出 | 用 `npx electron . --enable-logging` 查看控制台报错 |

## 4.7 本任务完成后：工作目录变化

**变化：`desktop\` 内新增 `node_modules\`（约 20 个目录）与 `package-lock.json`。**

```text
F:\14Electron\desktop\
├─ main.js
├─ package.json
├─ package-lock.json           ← 新增：依赖锁文件
├─ node_modules\               ← 新增：依赖（含 electron\dist\electron.exe）
└─ build\  (icon.png, icon.ico, package.ps1)
```

---

# 任务五：打包为 Windows 可执行文件

## 5.1 工作目录

- **工作目录路径**：`F:\14Electron\desktop`（执行打包脚本）
- **输出目录**：`F:\14Electron\dist\Electron-Mkdocs-win32-x64`

## 5.2 操作流程图

![任务五 操作流程](images/flow-05-package.svg)

流程说明：

| 步骤 | 操作 | 目的 |
| --- | --- | --- |
| 1 | 编写 `build\package.ps1` | 把打包动作固化为可重复执行的脚本 |
| 2 | 复制 Electron 运行时 | 得到"浏览器 + 外壳"本体 |
| 3 | 重命名主程序 | `electron.exe` → `Electron-Mkdocs.exe` |
| 4 | 写入应用代码与站点 | `resources\app` + `resources\site` |
| 5 | `npm run package` | 一键执行以上全过程并打印结果 |

## 5.3 步骤 1：编写打包脚本

`F:\14Electron\desktop\build\package.ps1` 五个阶段的职责：

| 阶段 | 代码要点 | 作用 |
| --- | --- | --- |
| 0 校验 | `Test-Path ...electron.exe`、`Test-Path ...site\index.html` | 缺输入直接报错，避免产出残缺包 |
| 1 清理 | `Remove-Item $appDir -Recurse -Force` | 保证每次都是干净输出 |
| 2 复制运行时 | `Copy-Item $runtimeDir\* $appDir -Recurse` | 复制 exe、dll、`locales`、`resources` |
| 3 重命名 | `Rename-Item electron.exe Electron-Mkdocs.exe` | 产物具备独立程序名 |
| 4 写应用 | 复制 `main.js`、`package.json`、`build\icon.png` 到 `resources\app`；删除 `default_app.asar` | Electron 会自动加载 `resources\app` |
| 5 放站点 | 复制 `..\site` 到 `resources\site` | 运行期由 `app://site/` 读取 |

脚本完整内容见 [附录 C.2](#c2-打包脚本-buildpackageps1)。

## 5.4 步骤 2：执行打包

```powershell
cd F:\14Electron\desktop
npm run package
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `npm run package` | 调用 `package.ps1` | 等价于 `powershell -ExecutionPolicy Bypass -File build/package.ps1` |
| `-ExecutionPolicy Bypass` | 绕过脚本执行策略 | 避免"禁止运行脚本"的报错 |

执行效果：

![打包过程输出](images/step-06-package.png)

日志逐行解释：

| 输出行 | 含义 |
| --- | --- |
| `> electron-mkdocs@1.0.0 package` | npm 回显执行的脚本 |
| `> powershell -ExecutionPolicy Bypass -File build/package.ps1` | 实际命令 |
| `[1/5] 输出目录已就绪` | 已清空并创建 `dist\Electron-Mkdocs-win32-x64` |
| `[2/5] Electron 运行时复制完成` | exe、dll、`locales`、`resources` 已就位 |
| `[3/5] 可执行文件已重命名` | 已生成 `Electron-Mkdocs.exe` |
| `[4/5] 应用代码已写入 resources\app` | `main.js`、`package.json`、`icon.png` 就位 |
| `[5/5] 站点文件已复制到 resources\site` | 站点随应用一起分发 |
| `打包完成：...\Electron-Mkdocs.exe` | 最终产物路径 |
| `目录体积：364.3 MB` | 产物体积（Electron 运行时占绝大部分） |

## 5.5 步骤 3：检查产物结构

```powershell
cd F:\14Electron\dist\Electron-Mkdocs-win32-x64
Get-Item Electron-Mkdocs.exe | Select-Object Name, Length
Get-ChildItem resources -Depth 1 | Select-Object FullName
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `Get-Item ...Electron-Mkdocs.exe` | 查看主程序大小 | 实测 250,922,496 字节 |
| `Get-ChildItem resources -Depth 1` | 查看资源目录两层结构 | 应看到 `resources\app` 与 `resources\site` |

执行效果：

![打包产物结构](images/step-07-dist.png)

产物结构：

```text
F:\14Electron\dist\Electron-Mkdocs-win32-x64\
├─ Electron-Mkdocs.exe            主程序（250.9 MB）
├─ *.dll                          Chromium / V8 / FFmpeg 等运行库
├─ *.pak、*.bin、*.dat            界面资源与快照
├─ locales\                       多语言包
└─ resources\
   ├─ app\                        应用代码
   │  ├─ main.js
   │  ├─ package.json
   │  └─ build\icon.png
   └─ site\                       MkDocs 站点（42 个 HTML）
      ├─ index.html
      ├─ assets\  books\  scenes\  search\  tools\
```

| 目录 | 为什么必须存在 |
| --- | --- |
| `Electron-Mkdocs.exe` | 应用入口 |
| `resources\app\package.json` | Electron 依据 `main` 字段找 `main.js` |
| `resources\site\` | 站点全部内容，缺一个目录就会出现 404 |
| `locales\`、`*.dll`、`*.pak` | Chromium 运行依赖，删除会导致启动失败 |

## 5.6 本任务完成后：工作目录变化

**变化：新增 `dist\` 输出目录。**

```text
F:\14Electron\
├─ mkdocs.yml
├─ docs\
├─ site\
├─ desktop\
└─ dist\                                  ← 新增
   └─ Electron-Mkdocs-win32-x64\          绿色版应用（364.3 MB）
      ├─ Electron-Mkdocs.exe
      └─ resources\  (app\ , site\)
```

---

# 任务六：验证与分发打包产物

## 6.1 工作目录

- **工作目录路径**：`F:\14Electron\dist\Electron-Mkdocs-win32-x64`
- **验证要点**：该目录可整体拷贝到任意路径（甚至 U 盘），**不依赖** `desktop\node_modules`

## 6.2 操作流程图

![任务六 操作流程](images/flow-06-verify.svg)

流程说明：

| 步骤 | 操作 | 目的 |
| --- | --- | --- |
| 1 | 检查产物目录 | 确认 exe 与 `resources` 齐全 |
| 2 | 双击 `Electron-Mkdocs.exe` | 验证独立运行 |
| 3 | 点击导航、试用搜索 | 验证资源与协议 |
| 4 | 压缩整个目录分发 | 避免缺文件 |
| 5 | 记录注意事项 | 见任务总结 |

## 6.3 步骤 1：脱离工程目录启动

```powershell
cd F:\14Electron\dist\Electron-Mkdocs-win32-x64
.\Electron-Mkdocs.exe
```

| 指令 | 作用 | 说明 |
| --- | --- | --- |
| `cd` 到产物目录 | 模拟"用户拿到包"的场景 | 关键：不在 `desktop` 目录下运行 |
| `.\Electron-Mkdocs.exe` | 启动应用 | 也可直接用资源管理器双击 |

执行效果：

![打包后的 exe 运行界面（已通过站内导航进入 WorkBuddy 页面）](images/step-09-app-packaged.png)

## 6.4 步骤 2：功能验证清单

| 验证项 | 操作方法 | 通过标准 |
| --- | --- | --- |
| 启动 | 双击 exe | 3 秒内出现窗口，标题为"大模型与智能体" |
| 首页 | 默认加载 | 正文与配色正常，无 404 文本 |
| 左侧导航 | 点击"人工智能技术"→"WorkBuddy" | 页面切换正常，刷新后仍正常 |
| 搜索 | 输入"智能体" | 出现结果并支持跳转 |
| 明暗模式 | 点击右上角图标 | 主题切换生效 |
| 代码复制 | 在任意代码块点"复制" | 提示复制成功（需要安全上下文） |
| 外链 | 点击站外链接 | 由系统默认浏览器打开，应用内不跳走 |
| 关窗即退出 | 关闭窗口 | 进程结束，无残留 |

## 6.5 步骤 3：打包分发

```powershell
cd F:\14Electron\dist
Compress-Archive -Path .\Electron-Mkdocs-win32-x64 -DestinationPath .\Electron-Mkdocs-1.0.0-win32-x64.zip -Force
```

| 指令 | 参数 | 作用 |
| --- | --- | --- |
| `Compress-Archive` | `-Path` | 要压缩的目录（压缩的是**整个目录**） |
| | `-DestinationPath` | 输出 zip 路径 |
| | `-Force` | 覆盖同名 zip |

> 分发时只需给出这个 zip；解压后双击 `Electron-Mkdocs.exe` 即可运行。

## 6.6 本任务完成后：工作目录变化

**变化：`dist\` 内可能新增分发用 zip；其余目录不变。**

```text
F:\14Electron\dist\
├─ Electron-Mkdocs-win32-x64\        （可执行目录）
└─ Electron-Mkdocs-1.0.0-win32-x64.zip  ← 可选：分发压缩包
```

---

# 任务总结

## 一、任务完成情况

| 任务 | 目标 | 完成情况 | 客观证据 |
| --- | --- | --- | --- |
| 任务一 | 环境与项目认知 | 已完成 | Python 3.13.16 / MkDocs 1.6.1 / Material 9.8.3 / Node 26.13.0 / npm 11.20.0 |
| 任务二 | 构建 MkDocs 站点 | 已完成 | `site\` 共 42 个 HTML、100 个文件，构建耗时约 2 秒 |
| 任务三 | 创建 Electron 工程 | 已完成 | `desktop\main.js`、`package.json`、`build\` 齐备 |
| 任务四 | 安装依赖并验证 | 已完成 | `electron@45.8.2` 安装成功，开发模式窗口渲染正常 |
| 任务五 | 打包为可执行文件 | 已完成 | `Electron-Mkdocs.exe`（250.9 MB），目录体积 364.3 MB |
| 任务六 | 验证与分发 | 已完成 | 脱离工程目录独立启动，导航/搜索/主题均正常 |

## 二、关键数据

| 指标 | 数值 |
| --- | --- |
| Markdown 源文档 | 41 个（`index.md` + `books` 8 + `scenes` 5 + `tools` 27） |
| 构建产物 HTML | 42 个（含 `404.html`） |
| 构建产物文件总数 | 100 个 |
| 构建告警 | 21 条（全部为 `docs\tools\dsh\` 死链） |
| 主程序体积 | 250,922,496 字节（约 239 MB） |
| 产物目录体积 | 364.3 MB |
| Electron 版本 | 45.8.2 |

## 三、工作目录前后对比

**任务完成前：**

```text
F:\14Electron\
├─ mkdocs.yml
├─ 任务.md
└─ docs\
```

**任务完成后：**

```text
F:\14Electron\
├─ mkdocs.yml                       （未变动）
├─ 任务.md                           （未变动）
├─ docs\                            （未变动）
├─ site\                            ★ 新增：MkDocs 构建产物
├─ desktop\                         ★ 新增：Electron 桌面工程
│  ├─ main.js  ├─ package.json  ├─ package-lock.json
│  ├─ node_modules\                 （electron 运行时）
│  └─ build\  (icon.png, icon.ico, package.ps1)
├─ dist\                            ★ 新增：打包输出
│  └─ Electron-Mkdocs-win32-x64\  (Electron-Mkdocs.exe + resources\)
├─ images\                          ★ 新增：本手册截图与流程图
├─ Electron+Mkdocs打包手册.md        ★ 新增：本手册
└─ Electron+Mkdocs打包手册.html      ★ 新增：本手册（网页版）
```

## 四、注意事项

1. **构建不要加 `--strict`**：`docs\tools\dsh\` 下有 21 条死链，严格模式会直接中断构建；应改用默认模式，并另立任务修复死链。
2. **不要用 `loadFile()` 加载 `site\index.html`**：`file://` 下 `fetch` 被禁止，搜索会静默失效；必须用自定义协议 `app://` + `supportFetchAPI`。
3. **站点根目录定位要"双候选"**：打包后是 `resources\site`，开发时是 `..\site`，用 `existsSync(index.html)` 判断最稳，不要只靠 `app.isPackaged`。
4. **必须显式给出 MIME 类型**：否则 CSS/JS/JSON 会被当成二进制流，表现为"只有文字没有样式""搜索无法解析"。
5. **协议处理必须做 `../` 越权校验**：否则 `app://site/../../` 可能读到站点目录之外的文件。
6. **分发必须整目录压缩**：单独拷贝 exe 会缺少 `*.dll`、`*.pak`、`locales\`、`resources\`，程序无法启动。
7. **站点内容更新需要重新走一遍"构建 + 打包"**：`site\` 是快照，改完 `docs\` 必须重新 `mkdocs build` 再 `npm run package`。
8. **离线环境下没有 Google Fonts**：Material 主题会回退到系统字体，属正常降级；若需完全一致，可自行在站点内托管字体。
9. **锁定版本**：`package.json` 固定 `electron: 45.8.2`，团队复现请用 `npm ci`，避免 minor 升级引入行为差异。
10. **网络受限导致 Electron 二进制下载失败时的处理**：见 [附录 A](#附录-a网络受限时手动安装-electron-运行时)。
11. **打包工具选型**：本手册采用"复制运行时 + `resources\app`"的组装方式，等价于 electron-packager 的核心动作；在部分新版本 Node 下 `extract-zip` 会卡住、`winCodeSign` 下载可能超时，自建脚本可完全规避这两类问题。
12. **体积优化方向**（按需）：将 `resources\app` 打成 `app.asar`、删除无用 `locales\`、去掉 `*.map` 与文档附件，可将 364 MB 压到约 200 MB 以内。

## 五、可复用清单（下次打包照此执行）

```powershell
# 1. 构建站点
cd F:\14Electron
python -m mkdocs build

# 2. 安装依赖（首次或依赖变更时）
cd F:\14Electron\desktop
npm ci

# 3. 开发模式自检
npm start

# 4. 打包
npm run package

# 5. 验证并分发
cd F:\14Electron\dist\Electron-Mkdocs-win32-x64
.\Electron-Mkdocs.exe
```

---

# 附录

## 附录 A：网络受限时手动安装 Electron 运行时

若 `npx electron --version` 报 `Electron failed to install correctly`，说明 `node_modules\electron\dist` 为空，可按下面步骤补齐（本机实际执行过）：

```powershell
cd F:\14Electron\desktop

# 1. 从国内镜像下载对应版本运行时压缩包（约 151 MB）
curl.exe -L -o "$env:TEMP\electron-v45.8.2-win32-x64.zip" `
  "https://npmmirror.com/mirrors/electron/45.8.2/electron-v45.8.2-win32-x64.zip"

# 2. 解压到 Electron 期望的目录
Expand-Archive -Path "$env:TEMP\electron-v45.8.2-win32-x64.zip" `
  -DestinationPath node_modules\electron\dist -Force

# 3. 写入可执行文件名（必须为纯 ASCII，不能用 UTF-16 编码写入）
[System.IO.File]::WriteAllText("$PWD\node_modules\electron\path.txt", "electron.exe")

# 4. 验证
npx electron --version
```

| 步骤 | 作用 | 常见坑 |
| --- | --- | --- |
| 1 下载 | 取官方压缩包 | GitHub Release 直连可能超时，改用镜像 |
| 2 解压 | 得到 `electron.exe` 等文件 | 目录必须是 `node_modules\electron\dist` |
| 3 写 `path.txt` | Electron 的启动器据此找 exe | 用 `Set-Content` 默认会写成 UTF-16，导致找不到文件 |
| 4 验证 | 输出 `v45.8.2` 即成功 | 若仍失败，删除 `node_modules\electron` 重来 |

## 附录 B：常用指令速查

| 指令 | 作用 |
| --- | --- |
| `python -m mkdocs serve` | 本地热重载预览（默认 `http://127.0.0.1:8000`） |
| `python -m mkdocs build --clean` | 清理后重新构建 |
| `npm start` | 开发模式运行桌面应用 |
| `npm run package` | 打包为可执行目录 |
| `npx electron . --enable-logging` | 开发模式并输出控制台日志，用于排错 |
| `npm ls --depth=0` | 查看直接依赖 |
| `Compress-Archive -Path .\Electron-Mkdocs-win32-x64 -DestinationPath out.zip` | 打包分发 |

## 附录 C：完整源码

### C.1 `desktop\main.js`

```javascript
// Electron 主进程入口：用自定义协议 app:// 托管 MkDocs 构建产物 site 目录
const { app, BrowserWindow, Menu, dialog, protocol, net, shell } = require('electron');
const fs = require('node:fs/promises');
const { existsSync } = require('node:fs');
const path = require('node:path');

// 自定义协议名与固定主机名，页面地址形如 app://site/index.html
const SCHEME = 'app';
const HOST = 'site';

// 站点根目录：打包后位于 resources/site，开发时位于项目根目录的 site
const SITE_ROOT = [
  path.join(process.resourcesPath, 'site'),
  path.join(__dirname, '..', 'site')
].find((dir) => existsSync(path.join(dir, 'index.html')));

// 常见静态资源的 MIME 类型，保证浏览器按正确方式解析
const MIME_TYPES = {
  '.html': 'text/html; charset=utf-8',
  '.css': 'text/css; charset=utf-8',
  '.js': 'text/javascript; charset=utf-8',
  '.mjs': 'text/javascript; charset=utf-8',
  '.json': 'application/json; charset=utf-8',
  '.svg': 'image/svg+xml',
  '.png': 'image/png',
  '.jpg': 'image/jpeg',
  '.jpeg': 'image/jpeg',
  '.gif': 'image/gif',
  '.webp': 'image/webp',
  '.ico': 'image/x-icon',
  '.woff': 'font/woff',
  '.woff2': 'font/woff2',
  '.ttf': 'font/ttf',
  '.otf': 'font/otf',
  '.map': 'application/json; charset=utf-8',
  '.xml': 'application/xml; charset=utf-8',
  '.txt': 'text/plain; charset=utf-8',
  '.webmanifest': 'application/manifest+json',
  '.gz': 'application/gzip'
};

// 必须在 app ready 之前注册协议特权，标准协议 + 安全上下文，保证 fetch 与剪贴板可用
protocol.registerSchemesAsPrivileged([
  {
    scheme: SCHEME,
    privileges: { standard: true, secure: true, supportFetchAPI: true, corsEnabled: true, stream: true }
  }
]);

/**
 * 把 app://site/<相对路径> 映射为站点目录内的真实文件路径
 */
function resolveSiteFile(requestUrl) {
  const url = new URL(requestUrl);
  let pathname = decodeURIComponent(url.pathname);
  if (pathname === '' || pathname.endsWith('/')) {
    pathname += 'index.html';
  }
  const target = path.normalize(path.join(SITE_ROOT, pathname));
  const root = path.normalize(SITE_ROOT + path.sep);
  // 阻止 ../ 越权访问站点目录之外的文件
  if (!target.startsWith(root)) {
    return null;
  }
  return target;
}

/**
 * 注册 app:// 协议处理器：读取站点目录中的文件并带上正确的 Content-Type 返回
 */
function registerSiteProtocol() {
  protocol.handle(SCHEME, async (request) => {
    let filePath = resolveSiteFile(request.url);
    if (!filePath) {
      return new Response('403 Forbidden', { status: 403, headers: { 'content-type': 'text/plain; charset=utf-8' } });
    }
    try {
      const stat = await fs.stat(filePath);
      // 访问的是目录时补上 index.html
      if (stat.isDirectory()) {
        filePath = path.join(filePath, 'index.html');
      }
      const data = await fs.readFile(filePath);
      const mime = MIME_TYPES[path.extname(filePath).toLowerCase()] || 'application/octet-stream';
      return new Response(data, { status: 200, headers: { 'content-type': mime } });
    } catch (err) {
      return new Response(`404 Not Found: ${path.basename(filePath)} (${err.code || err.message})`, {
        status: 404,
        headers: { 'content-type': 'text/plain; charset=utf-8' }
      });
    }
  });
}

/**
 * 创建中文菜单，保留常用视图操作
 */
function buildMenu() {
  const template = [
    {
      label: '文件',
      submenu: [{ role: 'quit', label: '退出' }]
    },
    {
      label: '视图',
      submenu: [
        { role: 'reload', label: '重新加载' },
        { role: 'toggleDevTools', label: '开发者工具' },
        { type: 'separator' },
        { role: 'resetZoom', label: '实际大小' },
        { role: 'zoomIn', label: '放大' },
        { role: 'zoomOut', label: '缩小' },
        { type: 'separator' },
        { role: 'togglefullscreen', label: '全屏' }
      ]
    },
    {
      label: '帮助',
      submenu: [
        {
          label: '关于 Electron-Mkdocs',
          click: () => {
            dialog.showMessageBox(BrowserWindow.getFocusedWindow(), {
              type: 'info',
              title: '关于',
              message: 'Electron-Mkdocs 1.0.0',
              detail: '基于 Electron 封装的 MkDocs 静态站点离线阅读器',
              buttons: ['确定'],
              noLink: true
            });
          }
        }
      ]
    }
  ];
  Menu.setApplicationMenu(Menu.buildFromTemplate(template));
}

/**
 * 创建主窗口并加载站点首页
 */
function createWindow() {
  const win = new BrowserWindow({
    width: 1360,
    height: 900,
    minWidth: 960,
    minHeight: 600,
    title: '大模型与智能体',
    backgroundColor: '#ffffff',
    icon: path.join(__dirname, 'build', 'icon.png'),
    show: false,
    webPreferences: {
      contextIsolation: true,
      nodeIntegration: false,
      sandbox: true,
      spellcheck: false
    }
  });

  // 页面渲染完成后再显示，避免白屏闪烁
  win.once('ready-to-show', () => win.show());

  // 站内链接继续在应用内打开，站外链接交给系统浏览器
  win.webContents.setWindowOpenHandler(({ url }) => {
    if (/^https?:/i.test(url)) {
      shell.openExternal(url);
    }
    return { action: 'deny' };
  });

  win.webContents.on('will-navigate', (event, url) => {
    if (!url.startsWith(`${SCHEME}://`)) {
      event.preventDefault();
      if (/^https?:/i.test(url)) {
        shell.openExternal(url);
      }
    }
  });

  win.loadURL(`${SCHEME}://${HOST}/`);
  return win;
}

app.whenReady().then(() => {
  registerSiteProtocol();
  buildMenu();
  createWindow();

  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) {
      createWindow();
    }
  });
});

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') {
    app.quit();
  }
});
```

### C.2 打包脚本 `build\package.ps1`

```powershell
# 打包脚本：把 node_modules 中的 Electron 运行时与 site 站点组装成可执行程序
# 用法：npm run package  或  powershell -ExecutionPolicy Bypass -File build/package.ps1
$ErrorActionPreference = 'Stop'

# 工程目录（desktop）与工作目录（F:\14Electron）
$projectDir = Split-Path -Parent $PSScriptRoot
$workDir = Split-Path -Parent $projectDir

$runtimeDir = Join-Path $projectDir 'node_modules\electron\dist'   # Electron 运行时
$siteDir = Join-Path $workDir 'site'                              # MkDocs 构建产物
$outRoot = Join-Path $workDir 'dist'                              # 输出根目录
$appDir = Join-Path $outRoot 'Electron-Mkdocs-win32-x64'          # 应用目录
$exeName = 'Electron-Mkdocs.exe'

# 0. 检查输入是否齐备
if (-not (Test-Path (Join-Path $runtimeDir 'electron.exe'))) {
    throw "未找到 Electron 运行时，请先在 desktop 目录执行 npm install"
}
if (-not (Test-Path (Join-Path $siteDir 'index.html'))) {
    throw "未找到站点产物，请先在 F:\14Electron 执行 python -m mkdocs build"
}

# 1. 清理并创建输出目录
if (Test-Path $appDir) {
    Remove-Item $appDir -Recurse -Force
}
New-Item -ItemType Directory -Force -Path $appDir | Out-Null
Write-Host "[1/5] 输出目录已就绪：$appDir"

# 2. 复制 Electron 运行时（含 electron.exe、dll、locales、resources 等）
Copy-Item -Path (Join-Path $runtimeDir '*') -Destination $appDir -Recurse -Force
Write-Host "[2/5] Electron 运行时复制完成"

# 3. 重命名可执行文件
Rename-Item -Path (Join-Path $appDir 'electron.exe') -NewName $exeName
Write-Host "[3/5] 可执行文件已重命名：$exeName"

# 4. 写入应用代码：resources\app 目录（Electron 会自动加载其中的 package.json）
$appRes = Join-Path $appDir 'resources\app'
New-Item -ItemType Directory -Force -Path (Join-Path $appRes 'build') | Out-Null
Copy-Item -Path (Join-Path $projectDir 'main.js') -Destination $appRes -Force
Copy-Item -Path (Join-Path $projectDir 'package.json') -Destination $appRes -Force
Copy-Item -Path (Join-Path $projectDir 'build\icon.png') -Destination (Join-Path $appRes 'build') -Force
# 删除 Electron 自带的示例应用，避免混淆
Remove-Item -Path (Join-Path $appDir 'resources\default_app.asar') -Force -ErrorAction SilentlyContinue
Write-Host "[4/5] 应用代码已写入 resources\app"

# 5. 复制站点到 resources\site
Copy-Item -Path $siteDir -Destination (Join-Path $appDir 'resources\site') -Recurse -Force
Write-Host "[5/5] 站点文件已复制到 resources\site"

# 汇总输出
$size = [math]::Round(((Get-ChildItem $appDir -Recurse -File | Measure-Object -Property Length -Sum).Sum / 1MB), 1)
Write-Host ""
Write-Host "打包完成：$(Join-Path $appDir $exeName)"
Write-Host "目录体积：$size MB"
```

### C.3 `desktop\package.json`

```json
{
  "name": "electron-mkdocs",
  "productName": "Electron-Mkdocs",
  "version": "1.0.0",
  "description": "把 MkDocs 构建出的 site 静态站点封装为 Windows 桌面应用",
  "main": "main.js",
  "author": "百千维人工智能教育",
  "license": "MIT",
  "private": true,
  "scripts": {
    "start": "electron .",
    "package": "powershell -ExecutionPolicy Bypass -File build/package.ps1"
  },
  "devDependencies": {
    "electron": "45.8.2"
  }
}
```
