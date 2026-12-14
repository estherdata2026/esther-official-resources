# DataZhagu™ · 数据血缘分析平台

[English](README.en.md) | **简体中文**

**The Wise Guardian of Your Data | 您的数据智慧管家**

**DataZhagu™** 是一个企业级 SQL 数据血缘分析平台：从 SQL 文本中自动提取**列级别**的数据流转关系，覆盖 30 种 SQL 方言（含达梦、人大金仓、OceanBase、GaussDB 等信创数据库），并提供可视化血缘图谱、方向/深度/类型过滤/端点追溯等交互式血缘查询、上游溯源与下游影响分析。此外还能直接解析 **Kettle、SSIS、DataX、Informatica、dbt** 等 ETL 工具的作业文件，内置 AI 智能体助手、MCP Server 与数据质量引擎。

---

## 🆕 最新特性亮点（v0.15）

- **ETL 工具血缘分析** — 不再局限于 SQL 文本：直接上传 Kettle（.ktr/.kjb）、SSIS（.dtsx）、DataX（JSON）、Informatica PowerCenter（XML）、dbt 作业文件，即可获得 ETL 作业内部的**列级血缘**——数据从哪个源表经过哪些转换步骤流向哪个目标表，一目了然。已用 Kettle 官方样例仓 355 个真实作业全量回归验证。
- **AI 智能体助手** — 平台内置 AI 助手：支持接入自定义大模型端点（OpenAI 兼容接口、DeepSeek、通义千问等），可对分析结果进行**智能问答与血缘诊断**，帮你快速定位"这一列的血缘为什么断了"。
- **内置 MCP Server** — 提供 MCP（Model Context Protocol）端点与访问令牌管理，Claude Desktop、Cursor 等 AI 客户端可通过 MCP 直接查询列级血缘，把血缘能力带进你的 AI 工作流。
- **数据质量引擎** — 内置准确性/有效性等质量规则，策略绑定资产、定时调度、异步执行、Webhook 告警；支持行级采样核查、参考数据集比对与自定义检查，14+ 方言兼容。
- **T-SQL 血缘深度增强** — 对 SQL Server 存储过程做了系统性攻坚：EXEC 六种形态、INSERT..EXEC、游标生命周期、TRY/CATCH、PIVOT/UNPIVOT、表值函数（TVF）、SELECT INTO/临时表等复杂语法均能产出精确血缘。

---

> 🌐 **在线体验与申请授权**：访问官网 **[shumai-data.com](https://shumai-data.com)** — 注册即领 30 天全功能通用试用券。

---

## 仓库导航

| 内容 | 链接 |
|------|------|
| 🌐 官网（在线试用 / 申请授权） | [shumai-data.com](https://shumai-data.com) |
| 📦 下载安装包 | [GitHub Releases](https://github.com/estherdata2026/esther-official-resources/releases) · [Gitee 发行版](https://gitee.com/esther2026/esther-official-resources/releases) |
| 📚 产品说明书（中文） | [docs/zh/index.md](docs/zh/index.md) |
| 📚 产品说明书（英文） | [docs/en/index.md](docs/en/index.md) |
| 🐛 提交 Bug 反馈 / 💡 功能建议 | 官网注册用户提交工单：[shumai-data.com](https://shumai-data.com) |
| 📮 联系我们 | [support@shumai-data.com](mailto:support@shumai-data.com)（商务合作 / 授权咨询） |

> **说明**：本仓库仅发布程序安装包与产品文档，产品源代码不在本仓库中。

---

## 快速上手

以个人版 / 个人尊享版（Windows 安装包）为例，四步完成安装与激活：

```text
1. 领取试用授权：访问官网 shumai-data.com 注册并登录控制台，在「我的卡券」
   领取 30 天全功能通用试用券，到结算页 0 元下单，自动签发试用授权
2. 下载安装：在控制台「安装包下载」下载对应档位的 Windows 安装包
   （DataZhagu-setup-personal[-_plus]-<版本>.exe），双击安装后直接启动，
   无需登录
3. 提交指纹：首次启动会弹出「需要激活」引导，复制 64 位本机指纹，
   到官网控制台「License 管理」粘贴指纹并下载授权包（.epkg_bundle，
   仅本机可用）
4. 导入授权：在程序「授权管理」页导入授权包，立即生效，无需重启
```

- 个人版 / 个人尊享版为单机单用户形态，启动即用。
- 企业版为服务端部署（Python ≥ 3.10，`pip install esther` 后以 uvicorn 启动，浏览器访问 `http://<服务器IP>:8000`，初始账号 admin / admin123），用 `esther-cli license fingerprint` 获取指纹后按同样流程在官网控制台激活。
- 授权与机器指纹绑定，一台授权绑一台机器；换机可在客户端「设置 → 注销本机授权」导出注销凭证，到官网控制台「注销换机」释放名额后重新激活（每年 3 次，两次间隔 30 天）。

完整部署、授权与功能说明见[产品说明书](docs/zh/index.md)（[安装与授权](docs/zh/02-install-license.md) · [快速上手](docs/zh/03-quick-start.md)）。

---

## 核心能力速览

- **列级血缘分析** — 精确到字段级别的数据流转追踪，区分直传、转换、聚合、过滤、关联等 9 种边类型。
- **30 种 SQL 方言** — 覆盖 MySQL、PostgreSQL、Oracle、SQL Server、Snowflake、H2 等主流数据库，以及达梦、人大金仓、神通、瀚高、GBase、OceanBase、GaussDB 等信创数据库；支持方言自动检测。
- **ETL 工具作业解析** — Kettle、SSIS、DataX、Informatica PowerCenter、dbt 五类 ETL 作业文件直接解析，转换步骤与列级血缘合成一张图谱。
- **交互式血缘查询** — 方向 / 深度 / 类型过滤 / 端点追溯由服务端遍历，表级 / 列级一键切换，选中即全路径高亮；"表格"视图支持筛选、排序、分页与导出 CSV。
- **存储过程深度解析** — 支持 PL/SQL、PL/pgSQL、T-SQL、MySQL 存储过程，含局部变量、游标、控制流（IF/LOOP）、触发器（NEW/OLD）与跨过程调用；T-SQL 场景持续深度增强。
- **元数据采集任务** — 数据源与 SQL 脚本包双来源，差异合并自动增删改资产（删表不残留），运行日志、错误摘要与血缘快照。
- **影响分析** — 基于图数据库的上游溯源与下游影响查询，评估"改这一列会影响哪些报表"。
- **数据质量引擎** — 质量规则 + 策略绑定资产，定时调度、Webhook 告警、行级采样与参考数据集核查。
- **AI 助手与 MCP 集成** — 内置 AI 智能问答 / 血缘诊断，可接入自定义大模型；内置 MCP Server 供 Claude、Cursor 等 AI 客户端直连查询血缘。
- **三种使用方式** — Web UI 可视化界面（内置开发者 API 文档门户）、REST API（Swagger 文档自带）、命令行 CLI。

---

## 目录结构

```text
esther-official-resources/
├── README.md                        # 仓库首页（中文）
├── README.en.md                     # 仓库首页（英文）
├── docs/
│   ├── zh/                          # 产品说明书（中文，13 章）
│   ├── en/                          # Product manual (English, 13 chapters)
│   └── SUMMARY.md                   # 章节目录
└── .github/
    └── ISSUE_TEMPLATE/              # Bug 反馈 / 功能建议模板
```

---

## 支持与反馈

- 使用问题与 Bug、功能建议：请通过官网注册用户提交工单：[shumai-data.com](https://shumai-data.com)，反馈时尽量填写**SQL 文本、方言、期望结果与实际结果**，以便快速定位。
- 商务与授权咨询：欢迎联系 📮 [support@shumai-data.com](mailto:support@shumai-data.com)。
- 产品详情 / 在线试用 / 申请授权：请访问官网 [shumai-data.com](https://shumai-data.com)。

---

**DataZhagu™** — The Wise Guardian of Your Data | 您的数据智慧管家
