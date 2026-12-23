# DataZhagu™ · 从 SQL 文本里直接解析出列级血缘

[English](README.md) | **简体中文**

[![Release](https://img.shields.io/github/v/release/shumai-data/datazhagu?label=release)](https://github.com/shumai-data/datazhagu/releases)
[![License](https://img.shields.io/badge/license-commercial-blue)](#版本与授权)
[![Dialects](https://img.shields.io/badge/SQL%20dialects-30-informational)](#血缘内核)
[![Platform](https://img.shields.io/badge/desktop-Windows-lightgrey)](#快速上手桌面版)

**把 SQL 丢进来，得到一个可交互的列级血缘图。** 支持 30 种方言（含达梦、人大金仓、OceanBase、GaussDB），也能解析 Kettle、SSIS、DataX、Informatica、dbt 作业内部的列级血缘，以及 PL/SQL、PL/pgSQL、T-SQL、MySQL 存储过程。个人版全程本地运行，SQL 不上传。

![下游影响分析](docs/zh/assets/04-downstream-impact.png)

*选中一列，点「下游」：直连边、转换边、子查询中间步骤和最终报表，一张图里全在。*

| 从这里开始 | |
|---|---|
| 🚀 **30 天全功能试用** | [shumai-data.com](https://shumai-data.com) — 注册后在控制台领取试用券，在程序内激活 |
| 📦 **下载安装包** | [GitHub Releases](https://github.com/shumai-data/datazhagu/releases) · [Gitee 发行版](https://gitee.com/esther2026/esther-official-resources/releases) — 安装后需要授权才能运行，试用券在上一步领取 |
| 📚 **文档** | [中文说明书](docs/zh/index.md) · [English manual](docs/en/index.md) · [常见问题](docs/zh/12-faq.md) |
| 🐛 **技术支持 / 反馈** | 用账号在 [shumai-data.com](https://shumai-data.com) 提交工单，直达支持团队 |
| 📮 **商务与授权** | [support@shumai-data.com](mailto:support@shumai-data.com) |

---

## 为什么必须是列级

表级血缘只能告诉你「这两张表有关系」。它回答不了真正被问的那两个问题：*删掉这个字段，哪些报表会坏*；*这个数字为什么不对*。DataZhagu 把每一个**源列**对应到每一个**目标列**，把转换逻辑作为边的属性保留下来，并在服务端做遍历，所以深度不受浏览器限制。

![列级边](docs/zh/assets/04-hello-lineage.png)

*派生列会把表达式挂在边上——`price * qty` 写在边上，不是埋在脚本里。*

---

## 血缘内核

- **列级血缘，9 种边类型** — 直连、转换、聚合、过滤、关联等，每条边保留表达式，派生列自己就能说明自己。
- **30 种 SQL 方言，自动识别** — MySQL、PostgreSQL、Oracle、SQL Server、Snowflake、H2，以及达梦、人大金仓、神通、瀚高、GBase、OceanBase、GaussDB 等信创数据库。
- **深层过程解析** — PL/SQL、PL/pgSQL、T-SQL、MySQL：局部变量、游标、`IF`/`LOOP` 控制流、触发器（`NEW`/`OLD`）、跨过程调用；T-SQL 覆盖 `EXEC` 六种形态、`INSERT..EXEC`、`PIVOT`/`UNPIVOT`、表值函数、`SELECT INTO` 与临时表。
- **不只 SQL，还有 ETL 作业** — Kettle（`.ktr`/`.kjb`）、SSIS（`.dtsx`）、DataX（JSON）、Informatica PowerCenter（XML）、dbt；转换步骤与列级血缘合并进同一张图。已用 Kettle 官方样例仓的 355 个真实作业全量回归验证。
- **服务端遍历** — 按方向、深度、边类型、端点查询：上游溯源、下游影响、最上游来源、最终去向，不把整张图塞进浏览器。
- **元数据采集流水线** — 双来源（数据源直连 + SQL 脚本包）；差量合并自动增删改资产，源表删了不留残影；逐次运行的日志、错误汇总与血缘快照。
- **数据质量引擎** — 规则经策略绑定资产，定时调度、异步执行、Webhook 告警，支持行级采样与参考数据集比对，14+ 方言兼容。
- **AI 助手与 MCP** — 内置基于自有大模型端点（OpenAI 兼容、DeepSeek、通义千问等）的问答与血缘诊断；提供 MCP 端点，Claude Desktop、Cursor 可直接查询血缘。
- **三种使用形态** — Web UI（含开发者 API 文档）、REST API（Swagger）、命令行 CLI。

---

## 快速上手（桌面版）

Windows 安装包，个人版 / 个人尊享版。四步，启动无需登录：

```text
1. 领试用授权   访问 shumai-data.com 注册 → 控制台「我的卡券」领取 30 天
               全功能通用试用券 → 结算页 0 元下单，授权自动签发
2. 装          控制台「安装包下载」取 DataZhagu-setup-personal[-_plus]-<版本>.exe
               → 双击安装并启动
3. 报指纹      首启弹出激活引导，复制 64 位本机指纹 → 控制台「License 管理」
               粘贴并下载授权包（.epkg_bundle，仅本机可用）
4. 导授权      在程序「授权管理」页导入授权包，立即生效，无需重启
```

## 快速上手（服务端）

```bash
pip install esther                # Python >= 3.10
uvicorn esther.main:app --host 0.0.0.0 --port 8000
# 浏览器打开 http://<服务器IP>:8000，初始账号 admin / admin123
esther-cli license fingerprint    # 拿到指纹后按同样的控制台流程激活
```

完整部署、配置与授权： [安装与授权](docs/zh/02-install-license.md) · [快速上手](docs/zh/03-quick-start.md) · [配置说明](docs/zh/11-configuration.md)。

---

## 版本与授权

| 版本 | 形态 | 说明 |
|---|---|---|
| 个人版 / 个人尊享版 | 单机单用户桌面 | 全本地运行，启动即用 |
| 企业版 | 服务端部署 | `pip install esther`，Web UI + REST API |

- 授权与机器指纹绑定，**一台授权绑一台机器**。换机时在客户端导出注销凭证，到控制台释放名额后在新机重新激活（每年 3 次，两次间隔 30 天）。
- 30 天试用为全功能版本，不需要信用卡。

**关于本仓库。** 这里只发布**安装包与文档**——产品源代码不在本仓库中，安装包属于**商业软件**，不是开源项目。再分发安装包或授权包需书面许可；仓库内的文档可注明出处后引用或链接，但不得商业化转载。具体条款见 [LICENSE](LICENSE)。

---

## 文档目录

| 章 | 内容 | 章 | 内容 |
|---|---|---|---|
| 01 | [产品概述](docs/zh/01-overview.md) | 08 | [IDE 插件](docs/zh/08-ide-plugin.md) |
| 02 | [安装与授权](docs/zh/02-install-license.md) | 09 | [REST API](docs/zh/09-rest-api.md) |
| 03 | [快速上手](docs/zh/03-quick-start.md) | 10 | [命令行 CLI](docs/zh/10-cli.md) |
| 04 | [数据血缘](docs/zh/04-lineage.md) | 11 | [配置说明](docs/zh/11-configuration.md) |
| 05 | [元数据采集](docs/zh/05-metadata-pipelines.md) | 12 | [常见问题](docs/zh/12-faq.md) |
| 06 | [ETL 作业](docs/zh/06-etl.md) | 13 | [技术支持](docs/zh/13-support.md) |
| 07 | [AI 与 MCP](docs/zh/07-ai-mcp.md) | | |

<details>
<summary><b>v0.15 更新内容</b></summary>

- **ETL 工具血缘** — Kettle、SSIS、DataX、Informatica PowerCenter、dbt 作业文件现在能产出作业内部的列级血缘，已用 Kettle 官方样例仓 355 个真实作业全量回归。
- **AI 智能体助手** — 可接入自定义大模型端点（OpenAI 兼容、DeepSeek、通义千问），做问答与血缘诊断。
- **内置 MCP Server** — 带令牌管理的 MCP 端点，Claude Desktop、Cursor 可直接查询血缘。
- **数据质量引擎** — 规则经策略绑定资产，定时调度、Webhook 告警、行级采样。
- **T-SQL 深度增强** — `EXEC` 六种形态、`INSERT..EXEC`、游标生命周期、`TRY`/`CATCH`、`PIVOT`/`UNPIVOT`、表值函数、`SELECT INTO`、临时表。

</details>

---

## 仓库结构

```text
datazhagu/
├── README.md                        # 首页（英文）
├── README.zh.md                     # 首页（中文）
├── LICENSE                          # 仓库许可与使用条款
└── docs/
    ├── en/                          # 英文说明书，13 章 + 截图
    ├── zh/                          # 中文说明书，13 章 + 截图
    └── SUMMARY.md                   # 章节索引
```

---

## 支持与反馈

- **所有售前与售后沟通——演示、试用、授权、报价、Bug 反馈、功能建议**：用账号在 [shumai-data.com](https://shumai-data.com) 提交工单，直达支持团队，已授权账号响应更快。
- **反馈血缘结果不对或解析报错时**，请带上 **SQL 原文、方言、期望结果 vs 实际结果**——表名列名可以脱敏，但结构（表、列、语句形态）要保持不变，否则无法复现。
- **商务、OEM 与授权**：[support@shumai-data.com](mailto:support@shumai-data.com)。

---

**DataZhagu™** — 给那些必须回答「这个数字为什么不对」的人。
