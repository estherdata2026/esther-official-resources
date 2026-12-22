# DataZhagu™ · SQL Data Lineage Analysis Platform

**English** | [简体中文](README.zh.md)

**The Wise Guardian of Your Data**

**DataZhagu™** is an enterprise SQL data lineage analysis platform. It extracts **column-level** data flow relationships directly from SQL text, supports 30 SQL dialects (including Chinese domestic databases such as Dameng, Kingbase, OceanBase and GaussDB), and provides an interactive lineage graph with direction/depth/type-filter/endpoint lineage queries, upstream tracing and downstream impact analysis. It can also parse job files from ETL tools such as **Kettle, SSIS, DataX, Informatica and dbt**, and ships with an AI assistant, a built-in MCP server and a data quality engine.

---

## 🆕 What's New (v0.15)

- **ETL tool lineage** — beyond SQL text: upload Kettle (.ktr/.kjb), SSIS (.dtsx), DataX (JSON), Informatica PowerCenter (XML) or dbt job files and get **column-level lineage inside ETL jobs** — which source tables flow through which transformation steps into which targets. Fully regression-tested against 355 real jobs from the official Kettle sample repository.
- **AI assistant** — a built-in AI agent with pluggable model endpoints (OpenAI-compatible APIs, DeepSeek, Qwen, …) that answers questions about analysis results and performs **lineage diagnosis**, helping you quickly figure out why a column's lineage breaks.
- **Built-in MCP server** — an MCP (Model Context Protocol) endpoint with token management, so AI clients such as Claude Desktop or Cursor can query column-level lineage directly through MCP and bring lineage into your AI workflow.
- **Data quality engine** — built-in quality rules (accuracy, validity, …) bound to assets via policies, with scheduled runs, asynchronous execution and Webhook alerts; row-level sampling, reference dataset comparison and custom checks, compatible with 14+ dialects.
- **Deep T-SQL enhancements** — a systematic overhaul for SQL Server procedures: all six EXEC forms, INSERT..EXEC, cursor lifecycles, TRY/CATCH, PIVOT/UNPIVOT, table-valued functions (TVF), SELECT INTO / temp tables and more now produce precise lineage.

---

> 🌐 **Try online & apply for a license**: visit our website **[shumai-data.com](https://shumai-data.com)** — register to receive a 30-day full-feature trial coupon.

---

## Repository Guide

| What | Link |
|------|------|
| 🌐 Website (online trial / apply for a license) | [shumai-data.com](https://shumai-data.com) |
| 📦 Download the build | [GitHub Releases](https://github.com/estherdata2026/esther-official-resources/releases) · [Gitee releases](https://gitee.com/esther2026/esther-official-resources/releases) |
| 📚 Product manual (Chinese) | [docs/zh/index.md](docs/zh/index.md) |
| 📚 Product manual (English) | [docs/en/index.md](docs/en/index.md) |
| 🐛 Report a bug / 💡 Feature requests | Submit a ticket as a registered user at [shumai-data.com](https://shumai-data.com) |
| 📮 Contact us | [support@shumai-data.com](mailto:support@shumai-data.com) (business / licensing) |

> **Note**: this repository distributes program builds and product documentation only. Product source code is not hosted here.

---

## Quick Start

Take the Personal / Personal Plus edition (Windows installer) as an example — install and activate in four steps:

```text
1. Get a trial license: register at shumai-data.com and open the web console,
   claim a 30-day full-feature universal trial coupon under "My Coupons",
   then place a ¥0 order on the checkout page — the trial license is issued
   automatically
2. Download & install: download the Windows installer for your edition from
   the console ("Downloads", DataZhagu-setup-personal[-_plus]-<version>.exe),
   double-click to install and launch — no sign-in required
3. Submit the fingerprint: on first launch an activation guide appears;
   copy the 64-bit machine fingerprint, paste it in the console under
   "License Management" and download the license bundle (.epkg_bundle,
   bound to this machine only)
4. Import the license: import the bundle on the "License Management" page
   in the app — effective immediately, no restart needed
```

- Personal / Personal Plus are single-user desktop editions: launch and go.
- Enterprise edition is server-side: Python ≥ 3.10, `pip install esther`, start with uvicorn and open `http://<server-ip>:8000` (initial account admin / admin123). Use `esther-cli license fingerprint` on the server and activate through the same web-console flow.
- Licenses are fingerprint-bound, one license per machine. To migrate, run "Unbind this license" in the client settings, upload the unbind credential in the console, then re-activate on the new machine (3 times per year, 30 days apart).

See the [product manual](docs/en/index.md) for full deployment, licensing and feature documentation ([Install & Licensing](docs/en/02-install-licensing.md) · [Quick Start](docs/en/03-quick-start.md)).

---

## Key Capabilities

- **Column-level lineage** — field-level data flow tracking with 9 edge types: direct, transform, aggregation, filter, join and more.
- **30 SQL dialects** — covers mainstream databases (MySQL, PostgreSQL, Oracle, SQL Server, Snowflake, H2, …) and Chinese domestic databases (Dameng, Kingbase, Oscar, HighGo, GBase, OceanBase, GaussDB, …), with automatic dialect detection.
- **ETL job parsing** — direct parsing of five ETL tool formats (Kettle, SSIS, DataX, Informatica PowerCenter, dbt); transformation steps and column-level lineage merged into one graph.
- **Interactive lineage queries** — server-side traversal by direction / depth / type filters / endpoint tracing; one-click table-level vs. column-level views; full-path highlighting on selection; a spreadsheet "Table" view with filtering, sorting, pagination and CSV export.
- **Deep procedure parsing** — PL/SQL, PL/pgSQL, T-SQL and MySQL procedures, including local variables, cursors, control flow (IF/LOOP), triggers (NEW/OLD) and cross-procedure calls; T-SQL keeps getting deep enhancements.
- **Metadata extraction pipelines** — dual sources (data source connections + SQL script packages); diff-based merging automatically adds, updates and removes assets (dropped source tables leave no residue); run logs, error summaries and lineage snapshots.
- **Impact analysis** — graph-backed upstream tracing and downstream impact queries: find out which reports a column change would affect.
- **Data quality engine** — quality rules bound to assets via policies, with scheduled runs, Webhook alerts, row-level sampling and reference dataset checks.
- **AI assistant & MCP integration** — built-in AI Q&A / lineage diagnosis with pluggable models; a built-in MCP server for AI clients such as Claude and Cursor to query lineage directly.
- **Three ways to use** — Web UI (with a built-in developer API docs portal), REST API (with Swagger docs) and command-line CLI.

---

## Repository Layout

```text
esther-official-resources/
├── README.md                        # Home (English)
├── README.zh.md                     # Home (Chinese)
├── docs/
│   ├── zh/                          # Product manual (Chinese, 13 chapters)
│   ├── en/                          # Product manual (English, 13 chapters)
│   └── SUMMARY.md                   # Chapter index
└── .github/
    └── ISSUE_TEMPLATE/              # Bug report / feedback templates
```

---

## Support & Feedback

- For bugs and feature requests, submit a ticket as a registered user at [shumai-data.com](https://shumai-data.com). Please include the **SQL text, dialect, expected vs. actual result** so we can locate the issue quickly.
- For licensing & business inquiries, email 📮 [support@shumai-data.com](mailto:support@shumai-data.com).
- Product details / online trial / license application: visit our website at [shumai-data.com](https://shumai-data.com).

---

**DataZhagu™** — The Wise Guardian of Your Data | 您的数据智慧管家
