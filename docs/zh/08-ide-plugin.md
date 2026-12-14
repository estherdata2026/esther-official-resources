# 8. IDE 插件使用指南


**DataZhagu Toolkit** 是 DataZhagu 官方的 IDE 插件，提供 **VS Code** 与 **JetBrains**（IntelliJ IDEA / PyCharm 等，2021.3+）两个版本：在编辑器里直接分析 SQL 与 ETL 作业文件，生成列级血缘图并导出 CSV，无需切换到 DataZhagu 主界面。两个版本功能完全对齐，共用同一套血缘图界面；本章以 VS Code 版为例描述安装与设置。

### 8.1 设计形态：连接器模式

- 插件本身**不包含分析引擎代码**，只是一个"连接器"——所有血缘计算都在它连接的 DataZhagu 引擎上完成；
- 插件在各 IDE 插件市场**自由下载**（JetBrains 版随发版提供 zip 包），免费、不含任何授权逻辑；
- 授权门禁全部在**引擎侧**执行：插件把引擎返回的拒绝原因与引导文案如实呈现，不会静默失败；
- 插件与引擎全程本机 / 内网通信：不含遥测上报、不自动检查更新，SQL 与元数据不出你的电脑。

### 8.2 安装

**VS Code 版**

- 在 VS Code 扩展市场搜索 **DataZhagu Toolkit**（发布者：shumai）一键安装；
- 要求 VS Code ≥ 1.80；
- 也可使用随 DataZhagu 发版提供的 VSIX 安装包手动安装（见官网控制台下载页）。

**JetBrains 版（IntelliJ IDEA / PyCharm 等）**

- 发行包为 zip，随 DataZhagu 发版提供（见官网控制台下载页）；
- `Settings → Plugins → ⚙ → Install Plugin from Disk…` 选择 zip 后重启 IDE；
- 要求 JetBrains IDE ≥ 2021.3。

### 8.3 连接引擎

插件支持两种连接模式（设置项 `shumai.engine.mode`，默认 `auto`：配置了服务地址用企业模式，否则单机模式）：

| 模式 | 适用场景 | 配置方式 |
|------|----------|----------|
| **单机模式**（local） | 本机已安装 DataZhagu 桌面版（个人尊享版或以上） | 设置引擎程序路径 `shumai.engine.executablePath`（esther-server.exe，推荐用命令命令面板「选择引擎程序」，留空则自动探测常见安装位置）；插件自动拉起本机引擎，数据目录独立（`shumai.engine.dataDir`），用完可用「停止后台引擎」退出 |
| **企业模式**（remote） | 企业内网已部署的 DataZhagu 平台 | 填写服务地址 `shumai.engine.url`，并通过命令「设置平台 API Token」保存管理员分配的 `estm_` Token |

其他常用设置：

| 设置项 | 默认 | 说明 |
|--------|------|------|
| `shumai.language` | `auto` | 插件界面语言（自动 / 中文 / 英文） |
| `shumai.engine.startupTimeoutSec` | `30` | 等待本机引擎就绪的秒数 |
| `shumai.analyze.defaultDialect` | `auto` | 兜底方言（明确知道来源系统时建议固定方言） |
| `shumai.analyze.includeGlobs` | SQL/ETL 常见扩展名 | 文件夹分析的包含规则 |
| `shumai.analyze.excludeGlobs` | `target`、`node_modules`、`.git` | 文件夹分析的排除规则 |
| `shumai.analyze.maxFiles` | `200` | 单次文件夹分析的最大文件数 |
| `shumai.links.pricing` | 空 | 升级引导按钮跳转的定价页（留空不显示按钮，符合离线原则） |

> **JetBrains 版说明**：功能与上述命令完全一致，设置通过 IDE 的 Settings 界面完成；连接企业版引擎时额外提供「数据质量」面板（质量总分、pass/warn/fail 分布、近期检查明细）。

### 8.4 功能一览

| 命令 | 说明 |
|------|------|
| **分析选中 SQL**（analyzeSelection） | 选中编辑器中的 SQL 片段，一键生成列级血缘图（编辑器右键菜单或命令面板 `Ctrl+Shift+P`） |
| **分析文件血缘**（analyzeFile） | 分析整个文件：`.sql` 走 SQL 分析，`.ktr` / `.kjb` / `.dtsx` / `.json` / `.xml` 等 ETL 作业文件走 ETL 分析（编辑器右键 / 资源管理器右键 / 命令面板） |
| **分析文件夹血缘**（analyzeFolder） | 批量扫描所选文件夹（按包含 / 排除规则，上限 `maxFiles`），合并血缘结果 |
| **查看血缘图**（showGraph） | 打开 / 复用血缘图面板：节点分组、点击列高亮上下游、悬停查看转换表达式、解析警告列表 |
| **导出血缘 CSV**（exportLineageCsv） | 将当前血缘结果导出为 CSV 文件 |
| **连接设置**（connectionStatus） | 打开连接设置 QuickPick，重新连接引擎 |
| **诊断引擎连接**（diagnoseConnection） | 连接失败时按诊断树逐项排查 |
| **停止后台引擎**（stopLocalEngine） | 停止单机模式下由插件拉起的引擎进程 |
| **设置分析方言**（setDialect） | 修改默认分析方言 |
| **选择引擎程序**（chooseEnginePath） | 弹出文件选择框指定 esther-server.exe 路径 |
| **设置平台 API Token**（setPlatformToken） | 保存企业模式的 `estm_` API Token |

### 8.5 授权说明

- 插件功能按**引擎 License 白名单动态显隐**：插件本身不判断授权，一切以引擎握手返回的能力为准；
- IDE 插件属于**个人尊享版**及更高档位（企业版 / OEM 同样包含，30 天通用试用券同样放行）权益；
- 未授权时引擎会返回明确的引导文案（升级档位 / 导入授权），插件原样透传并按需附「查看升级选项」等按钮（定价页链接由 `shumai.links.pricing` 配置，默认留空不显示）；
- 提示"未找到 DataZhagu 引擎"：请先安装 DataZhagu 桌面版，并在插件设置「引擎路径」中指定 esther-server.exe 的位置。

---
