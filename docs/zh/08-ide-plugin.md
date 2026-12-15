# 8. IDE 插件使用指南


**DataZhagu Toolkit** 是 DataZhagu 官方的 IDE 插件，提供 **VS Code** 与 **JetBrains**（IntelliJ IDEA / PyCharm 等）两个版本：不用切换到 DataZhagu 主界面，就能在编辑器里对 SQL 与 ETL 文件做列级血缘分析、查看血缘图并导出 CSV。

- **连接器模式**：插件本身不含分析引擎，只负责把文件交给 DataZhagu 引擎处理并展示结果；
- **免费下载**：插件不含任何授权逻辑，能不能分析由本机 / 内网 DataZhagu 的授权档位决定——IDE 插件属于**个人尊享版**及以上权益（企业版 / OEM 同样包含，30 天试用券同样放行）；
- **全程离线**：分析与查询都在本机或企业内网完成，SQL 与元数据不出你的电脑；不含遥测上报、不自动检查更新。

> **使用前提**：本机已安装并激活 DataZhagu 桌面版（个人尊享版或以上），或能访问企业内网的 DataZhagu 平台。

### 8.1 安装插件

| 版本 | 系统要求 | 获取方式 |
|------|----------|----------|
| **VS Code** | VS Code 1.80 及以上 | 官网控制台下载 `.vsix` 手动安装 |
| **JetBrains** | IntelliJ IDEA、PyCharm 等 2021.3 及以上 | 官网控制台下载 zip 手动安装 |

**VS Code 版**

1. 从官网控制台「安装包下载」页下载 `datazhagu-toolkit-x.x.x.vsix`。
2. 打开 VS Code，点击左侧「扩展」图标（或按 `Ctrl+Shift+X`），点扩展视图右上角「…」菜单，选择 **从 VSIX 安装…**，选中下载的 `.vsix` 文件，按提示重新加载窗口。

   ![VS Code 从 VSIX 安装 DataZhagu Toolkit](assets/08-vscode-install.png)

3. 重新加载窗口后，插件安装成功，VS Code 自动打开 DataZhagu Toolkit 的插件详情页；也可以随时在扩展视图里点 **DataZhagu Toolkit** 打开。详情页左侧是已安装列表，右侧显示版本号、快速开始步骤、常用命令和常见问题——确认安装是否成功、检查版本号都在这里看。

   ![VS Code 安装成功后的插件详情页（左侧已安装列表 + 右侧快速开始 / 常用命令 / 常见问题 / 支持）](assets/08-vscode-installed.png)

**JetBrains 版**

1. 从官网控制台「安装包下载」页下载 JetBrains 版 zip 包。
2. 打开 `File → Settings → Plugins → ⚙（齿轮）→ Install Plugin from Disk…`，选中 zip 后重启 IDE。

   ![JetBrains Install Plugin from Disk：选中下载的 zip 包](assets/08-jb-install.png)

3. 重启后打开 `File → Settings → Plugins → Installed` 标签页，列表里出现 **DataZhagu Toolkit**（版本号、发布者），右侧详情页显示 Overview / What's New / Reviews 等信息——即为安装成功。

   ![JetBrains Plugins → Installed 标签页：DataZhagu Toolkit 已安装，右侧显示详情](assets/08-jb-installed.png)

安装完成后，两个版本各自出现以下入口（也是再次确认安装成功的标志）：

- **VS Code**：状态栏右下角出现两个指示器——引擎连接状态、当前分析方言；
- **JetBrains**：菜单栏 `Tools` 下出现 **DataZhagu Toolkit** 子菜单，状态栏出现连接状态控件，底部出现 **DataZhagu Toolkit** 工具窗（血缘图在这里展示）。

### 8.2 连接引擎（首次使用配置一次）

两个版本的连接方式逻辑相同，但入口和命令名不同：**VS Code 用命令面板 + 右下角状态栏**，**JetBrains 用 Tools 菜单 + 状态栏控件**。请对号入座看自己那一节。

两种工作方式：填了企业平台地址就走**企业模式**，否则走**单机模式**（默认自动判断）。

| 模式 | 适用场景 | 需要准备什么 |
|------|----------|--------------|
| **单机模式** | 本机装了 DataZhagu 桌面版（个人尊享版或以上） | 引擎程序位置（或让插件自动找） |
| **企业模式** | 企业内网已部署 DataZhagu 平台 | 平台地址 + 管理员分配的个人 API Token |

#### 8.2.1 VS Code 版

入口总览：

| 想做什么 | 怎么进 |
|----------|--------|
| 打开所有 DataZhagu 命令 | `Ctrl+Shift+P` → 输入 `DataZhagu` |
| 看当前连接状态 / 点一下打开设置 | 右下角状态栏里的「DataZhagu：…」指示器 |
| 看当前分析方言 / 切换方言 | 右下角状态栏里的「方言：…」指示器 |

**单机模式**

> 单机模式**不需要**配置 API Token。插件会自动向拉起的本地引擎索取 `X-Access-Token`（进程级、免人工干预），直接能用。

1. 按 `Ctrl+Shift+P` 打开命令面板，输入 `DataZhagu`，选择 **选择引擎程序**。
2. 在弹出的文件选择框里选中 DataZhagu 的**安装目录**（例如 `C:\Users\<你的用户名>\AppData\Local\Programs\Shumai\DataZhagu`），或直接选中 `esther-server.exe`，确定。
   - 这一步可以跳过：插件会自动到常见安装位置（含注册表）查找引擎；只有右下角状态栏出现「未找到 DataZhagu 引擎」时才需要手动指定。
3. 之后执行任意分析命令，插件会自动在后台拉起一个引擎实例并完成连接——数据目录独立（默认 `%LOCALAPPDATA%\Shumai\EstherIdeEngine`），与桌面版互不影响。
4. 用完后可执行命令 **停止后台引擎**，关闭这个后台实例。

![VS Code 命令面板：输入 DataZhagu 后列出全部插件命令，选中「选择引擎程序」](assets/08-engine-path.png)

**企业模式**

1. 先填平台地址：右下角点「DataZhagu：…」指示器 → **连接设置** → **打开设置**，在打开的 `settings.json` 里加一行：
   ```json
   "shumai.engine.url": "http://data-gov.internal:8000"
   ```
   （如果习惯图形界面，也可以直接在 VS Code 设置里搜 `shumai.engine.url` 填入）

   ![VS Code 设置界面：DataZhagu Toolkit 配置项，Engine Url 填平台地址](assets/08-remote-settings.png)
2. 在平台 Web UI 的「MCP Token」页（`http://<平台地址>/mcp-tokens`）创建一个个人 API Token（以 `estm_` 开头）。进入该页后点右上角「新建 Token / + New Token」，输入 Token 名称（例如「VS Code 插件」）和有效期，确认即可。

   ![平台 Web UI：MCP Token 页面弹出新建 Token 对话框（中文界面）](assets/08-platform-mcp-token.png)
3. 回到 VS Code，`Ctrl+Shift+P` → **设置平台 API Token**，粘贴 Token 回车保存（Token 只保存在本机凭据存储中）。
4. 需要更换或清除时，再次执行该命令：粘贴新 Token 即覆盖，留空回车即清除。

   VS Code 命令面板弹出的密码输入框如下（JetBrains 版弹出的是独立模态对话框，见 8.2.2 节那张图）：

   ![设置企业平台 Token：粘贴 estm_ 开头的个人 API Token，留空回车可清除](assets/08-set-token.png)

#### 8.2.2 JetBrains 版（IntelliJ IDEA / PyCharm 等）

入口总览：

| 想做什么 | 怎么进 |
|----------|--------|
| 打开所有 DataZhagu 命令 | 菜单栏 `Tools → DataZhagu Toolkit` |
| 看当前连接状态 | 右下角状态栏里的 DataZhagu 连接控件 |
| 改连接模式 / 引擎路径 / Token / 方言等所有设置 | `Settings` → 搜索 **DataZhagu Toolkit** → 进入配置页 |

**单机模式**

> 单机模式**不需要**配置 API Token。插件会自动向拉起的本地引擎索取 `X-Access-Token`（进程级、免人工干预），直接能用。

1. 打开 `Settings`，搜索 **DataZhagu Toolkit**，进入插件配置页。
2. 「连接模式」选 **local**（单机版）。
3. 「引擎程序路径」旁边点 **选择…**，在弹出的文件选择框里选中 DataZhagu 的**安装目录**（例如 `C:\Users\<你的用户名>\AppData\Local\Programs\Shumai\DataZhagu`），或直接选中 `esther-server.exe`，确定。
   - 留空也可以：插件会自动到常见安装位置（含注册表）查找引擎；只有连接控件显示「未找到 DataZhagu 引擎」时才需要手动指定。
4. 应用并确定，之后执行任意分析命令（`Tools → DataZhagu Toolkit → Analyze …`），插件自动在后台拉起一个引擎实例并完成连接——数据目录独立（默认 `%LOCALAPPDATA%\Shumai\EstherIdeEngine`），与桌面版互不影响。
5. 用完后可执行 `Tools → DataZhagu Toolkit → Stop Background Engine`，关闭这个后台实例。

![JetBrains Settings → DataZhagu Toolkit 配置页全貌：左侧导航定位到插件，连接模式选 local，右侧展示全部可配项（引擎路径、数据目录、启动超时、平台地址、方言、文件数上限、包含/排除 glob 等）](assets/08-jb-engine-path.png)

**企业模式**

1. 打开 `Settings → DataZhagu Toolkit`，「连接模式」选 **remote**（企业版）。
2. 「平台地址」填企业内网 DataZhagu 平台地址，例如 `http://data-gov.internal:8000`。
3. 在平台 Web UI 的「MCP Token」页（`http://<平台地址>/mcp-tokens`）创建一个个人 API Token（以 `estm_` 开头）。
4. 回到 IDE，菜单栏 `Tools → DataZhagu Toolkit → Set Platform Token`，弹出模态对话框后粘贴 Token，点 OK 保存（Token 只保存在本机凭据存储中）。

   ![JetBrains 设置企业平台 Token：模态对话框，粘贴 estm_ 开头 Token，OK 保存 / Cancel 取消](assets/08-jb-set-token.png)

5. 需要更换或清除时，再次执行该命令：粘贴新 Token 即覆盖，输入框留空点 OK 即清除。

#### 8.2.3 连接状态说明

| 状态栏显示（VS Code） | 含义 | 建议操作 |
|----------------------|------|----------|
| DataZhagu：未连接 | 还没连过引擎 | 执行一次分析，或点指示器 → 重新连接引擎 |
| DataZhagu：引擎启动中… | 正在拉起本机引擎 | 等待几秒 |
| DataZhagu：已连接（单机） | 本机引擎已就绪 | 可直接分析 |
| DataZhagu：已连接（企业） | 已连上企业平台 | 可直接分析 |
| DataZhagu：未授权 | 授权档位不含 IDE 插件，或未导入授权 | 按弹窗引导升级档位 / 导入授权 |
| DataZhagu：引擎版本过低 | 装的是个人基础版安装包（不含插件入口） | 升级到个人尊享版或以上后重新安装引擎 |
| DataZhagu：引擎已停止 | 后台引擎进程已退出 | 重新执行一次分析即可重启 |

> JetBrains 版状态栏控件显示的状态含义相同，只是文案略有差异。

#### 8.2.4 常用设置

| 设置项 | 默认 | 说明 |
|--------|------|------|
| `shumai.engine.mode` | `auto` | 连接方式：自动 / 单机版 / 企业版 |
| `shumai.engine.executablePath` | 空 | 单机模式的引擎程序路径，留空自动探测（推荐用「选择引擎程序」命令，免手填） |
| `shumai.engine.dataDir` | 空 | 插件托管引擎的数据目录，留空使用 `%LOCALAPPDATA%\Shumai\EstherIdeEngine` |
| `shumai.engine.startupTimeoutSec` | `30` | 等待本机引擎就绪的秒数（5–300） |
| `shumai.engine.url` | 空 | 企业模式的平台地址 |
| `shumai.analyze.defaultDialect` | `auto` | 默认分析方言；`auto` 由引擎自动识别，明确知道来源系统时建议固定方言 |
| `shumai.analyze.includeGlobs` | SQL / ETL 常见扩展名 | 文件夹分析的包含规则 |
| `shumai.analyze.excludeGlobs` | `target`、`node_modules`、`.git` | 文件夹分析的排除规则 |
| `shumai.analyze.maxFiles` | `200` | 单次文件夹分析的文件数上限（1–500） |
| `shumai.language` | `auto` | 插件界面语言（自动 / 中文 / 英文） |
| `shumai.links.pricing` | 空 | 升级引导按钮跳转的定价页；留空则不显示升级按钮 |

> **JetBrains 版的设置**：打开 `Settings`，搜索 **DataZhagu Toolkit**，设置项与上表一一对应（界面语言、连接模式、引擎路径、数据目录、启动超时、平台地址、分析方言、文件数上限、包含 / 排除规则、定价链接）。

### 8.3 三种分析方式

#### 8.3.1 分析选中的 SQL

适合临时验证一段 SQL 的血缘。

1. 在编辑器里选中要分析的一段 SQL（可多表关联、子查询、建表语句等）。
2. 右键选择 **分析选中 SQL**；或：
   - VS Code：按 `Ctrl+Shift+P` 输入 `DataZhagu` → **分析选中 SQL**；
   - JetBrains：`Tools → DataZhagu Toolkit → Analyze SQL Selection`。
3. 编辑器**侧边**会打开血缘图面板（JetBrains 在底部工具窗），标题显示当前文件名。

   JetBrains 编辑器右键的样子见 8.3.2 节截图；VS Code 右键菜单同类命令位置类似。

#### 8.3.2 分析整个文件

支持的类型：

| 文件类型 | 扩展名 |
|----------|--------|
| SQL 脚本 | `.sql` |
| Kettle（Pentaho） | `.ktr`（转换）、`.kjb`（作业） |
| SSIS | `.dtsx`、`.xml` |
| DataX | `.json` |

操作方式（右键菜单两边都有；命令行入口分版本）：

1. 在编辑器内右键 → **分析文件血缘**（JetBrains 右键显示为 **Analyze This File**）；
2. 在左侧资源管理器中右键该文件 → 同名命令；
3. VS Code：`Ctrl+Shift+P` → **分析文件血缘**（分析当前打开的文件）；JetBrains：`Tools → DataZhagu Toolkit → Analyze This File`。

   下图是 JetBrains 编辑器右键的样子（VS Code 右键同类命令在列表中位置类似）：

   ![JetBrains 编辑器右键菜单：DataZhagu: Analyze This File 高亮](assets/08-jb-context-menu.png)

> 其他扩展名的文件会提示「不支持的文件类型」，请先确认文件类型是否在上表中。

#### 8.3.3 分析整个文件夹（批量合并）

适合一次看清一个项目 / 一个目录里所有 SQL 与 ETL 作业的血缘合并关系。

1. 在左侧资源管理器中右键目标文件夹：
   - VS Code 显示为 **分析文件夹血缘**；
   - JetBrains 显示为 **Analyze Folder (Merge)**。

   下图是 JetBrains 资源管理器文件夹右键的样子：

   ![JetBrains 文件夹右键菜单：DataZhagu: Analyze Folder (Merge) 高亮](assets/08-jb-folder-menu.png)
2. 插件按规则收集文件：默认包含 `.sql`、`.ktr`、`.kjb`、`.dtsx`、`.json`，默认排除 `target`、`node_modules`、`.git` 目录。文件夹分析默认不收 `.xml`（单文件分析支持），如项目里是 SSIS 的 `.xml` 包，可在「包含规则」中补一条 `**/*.xml`。
3. 右下角弹出进度通知（先上传、再逐个解析），可随时点击取消。
4. 完成后血缘图标题显示「文件夹合并 · N 个文件」；同时在「输出」面板按文件列出成功 / 失败明细，以及每个文件的节点数、边数与警告数。

注意事项：

- 单次最多分析 `200` 个文件（由 `shumai.analyze.maxFiles` 控制，可调到 500）；超限时请选更小的子目录，或调高上限。
- 文件数超过 150 个、或总体积超过 10 MB 时，会先弹窗确认再开始，避免长时间等待。
- 建议把方言固定成实际来源数据库的方言；`auto` 由引擎按关键字猜测，混合方言的大目录容易识别偏差。

> **切换方言**：点击状态栏的方言指示器（VS Code），或在 JetBrains 中执行 **Set Analysis Dialect**，弹出列表选择即可；列表中有 `auto` 与 29 种数据库方言，已获得授权的方言会标注「已授权」。

### 8.4 看懂血缘图

血缘图面板在 VS Code 侧边面板（JetBrains 则在底部工具窗，外观一致，位置不同）打开，同一个窗口内重复分析会复用该面板。顶部依次是：方言徽标、当前文件名、搜索框、表级 / 列级切换、自定义、重置、导出按钮；中间是按表分组的节点卡片，不同表之间有带箭头的连线表示血缘方向。

![VS Code 版血缘图面板全貌：顶部方言徽标 oracle + 文件名 + 搜索 + 表级/列级 + 自定义/重置/导出；中间 dept 表 → dept_json_v 视图（绿色标注「视图」）](assets/08-graph-overview.png)

**顶部工具条**

- **方言徽标**：本次分析识别 / 指定的方言；
- **标题**：当前分析的文件名，或「文件夹合并 · N 个文件」；
- **警告数**（`⚠ N`）：点击展开解析警告列表，含警告码、说明与对应的 SQL 片段；
- **导出**：将当前血缘导出为 CSV（见 [8.5](#85-导出血缘-csv)）。

**图上的常用操作**

| 操作 | 效果 |
|------|------|
| 点击某一列 | 高亮该列的上游与下游链路，其余内容变淡 |
| 悬停连线上的 `ƒ` 徽章 | 查看该列的转换表达式（例如 `price * qty`） |
| 搜索（`Ctrl+F`） | 按表名 / 字段名查找节点，支持上一个 / 下一个匹配 |
| 筛选面板 | 「简化血缘」可切换**表级 / 列级**显示，并可勾选节点类型、边类型、是否显示孤立节点 |
| 重置 | 回到初始视图（恢复列级简化、清除选中与查询） |
| 全屏 | 血缘图铺满窗口，便于整体查看 |
| 点选节点或列后选择方向 | 查询其**上游**、**下游**或**双向**血缘 |
| 节点旁的 `+` | 沿上游 / 下游逐层展开更多血缘 |

### 8.5 导出血缘 CSV

1. 在血缘图工具条点击 **导出**；或命令行入口：
   - VS Code：`Ctrl+Shift+P` → **导出血缘 CSV**；
   - JetBrains：`Tools → DataZhagu Toolkit → Export Lineage CSV`。
2. 选择保存位置，完成后右下角提示「血缘 CSV 已保存到：<路径>」。

CSV 一行对应一条血缘边，列固定为：

| 列名 | 含义 |
|------|------|
| `source_fqn` | 上游对象全名（库.表） |
| `source_column` | 上游列名 |
| `target_fqn` | 下游对象全名 |
| `target_column` | 下游列名 |
| `edge_type` | 血缘类型：`DIRECT`（直接）、`TRANSFORM`（计算）等 |
| `transform_expr` | 计算表达式（直接映射时为空） |

### 8.6 命令一览

VS Code 在命令面板（`Ctrl+Shift+P`）输入 `DataZhagu` 即可看到全部命令；JetBrains 在 `Tools → DataZhagu Toolkit` 菜单中（菜单项为英文，如 `Analyze SQL Selection`、`Analyze This File`、`Analyze Folder (Merge)`）。

| 命令 | 用途 | 快捷入口 |
|------|------|----------|
| **分析选中 SQL** | 分析编辑器中选中的 SQL 片段 | 编辑器右键 / 命令面板 |
| **分析文件血缘** | 分析当前文件（`.sql` 或 ETL 文件） | 编辑器右键 / 资源管理器右键 / 命令面板 |
| **分析文件夹血缘** | 批量分析文件夹并合并血缘 | 资源管理器文件夹右键 |
| **查看血缘图** | 打开或切换到血缘图面板 | 命令面板 |
| **导出血缘 CSV** | 把当前血缘导出为 CSV 边表 | 图工具条「导出」/ 命令面板 |
| **连接设置** | 重新连接、选择引擎、打开设置、停止后台引擎 | 状态栏点击 |
| **诊断引擎连接** | 连接失败时给出排查提示 | 命令面板 / 报错弹窗 |
| **停止后台引擎** | 停止单机模式下插件拉起的引擎 | 命令面板 / 连接设置 |
| **设置分析方言** | 切换默认分析方言 | 状态栏方言指示器 / 命令面板 |
| **选择引擎程序** | 指定 `esther-server.exe` 或其安装目录 | 命令面板 / 报错弹窗 |
| **设置平台 API Token** | 保存企业模式的 `estm_` Token | 命令面板 / 401 弹窗 |

> **JetBrains 版差异**：核心血缘功能与 VS Code 版一致；连接企业平台且引擎包含数据质量模块时，底部工具窗会多出一个 **数据质量** 标签页（质量总分、pass / warn / fail 分布、近期检查明细，右上角可刷新）。个人版引擎不含该模块，标签页不会出现。

### 8.7 授权与常见问题

| 提示 | 原因 | 处理方式 |
|------|------|----------|
| 当前安装的 DataZhagu 是基础版，不包含 IDE 插件功能 | 装的是个人基础版安装包 | 升级到个人尊享版或以上，重新下载安装引擎 |
| 提示授权不含该功能 / 引导升级档位 | 当前授权档位不含 IDE 插件，或所用方言未授权 | 按弹窗点「查看升级方案」升级档位；方言问题请换已授权方言 |
| 引擎因未授权而启动失败 | 本机未导入有效授权文件 | 按弹窗点「打开激活页面」，导入授权后重试 |
| 未找到 DataZhagu 引擎 | 未安装桌面版，或安装位置不常见 | 安装 DataZhagu 桌面版；VS Code 执行 `Ctrl+Shift+P → 选择引擎程序`，JetBrains 在 `Settings → DataZhagu Toolkit` 里填路径 |
| 引擎启动超时 | 引擎启动慢或被安全软件拦截 | 先确认桌面版能正常打开，再在设置中调大「启动超时」 |
| API Token 已失效（401） | Token 被吊销或未配置 | 在平台「MCP Token」页重新创建，再执行「设置平台 API Token」 |
| 企业引擎已开启接口认证 | 企业平台要求每个请求都带 Token，插件里还没配置 | 按弹窗点「设置平台 Token」，或点「打开 MCP Token 页」创建后填入 |
| 无法连接引擎 / 分析失败 | 平台地址或引擎路径不对 | 点弹窗中的「诊断连接」，或重新执行「选择引擎程序」 |
| 所选文件夹文件数超过单次上限 | 目录太大 | 选更小的子目录，或调高「单次分析文件数上限」 |
| 提示不支持的文件类型 | 文件扩展名不在支持列表 | 仅支持 `.sql` 与 `.ktr` / `.kjb` / `.dtsx` / `.xml` / `.json` |

---
