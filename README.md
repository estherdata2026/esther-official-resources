# DataZhagu™ — Column-level SQL lineage, extracted from SQL text

[English](README.md) | [简体中文](README.zh.md)

[![Release](https://img.shields.io/github/v/release/shumai-data/datazhagu?label=release)](https://github.com/shumai-data/datazhagu/releases)
[![License](https://img.shields.io/badge/license-commercial-blue)](#editions--licensing)
[![Dialects](https://img.shields.io/badge/SQL%20dialects-30-informational)](#lineage-core)
[![Platform](https://img.shields.io/badge/desktop-Windows-lightgrey)](#quick-start-desktop)

**Point it at your SQL, get column-level lineage in an interactive graph.** 30 SQL dialects — including Dameng, Kingbase, OceanBase and GaussDB — plus column-level lineage inside Kettle, SSIS, DataX, Informatica and dbt jobs, and inside PL/SQL, PL/pgSQL, T-SQL and MySQL procedures. Personal editions run entirely on your own machine: no SQL text is sent anywhere.

![Downstream impact analysis](docs/en/assets/04-downstream-impact.png)

*Select one column, ask for downstream: direct edges, transform edges, subquery steps and the final reports — in one graph.*

| Start here | |
|---|---|
| 🚀 **Free 30-day trial** | [shumai-data.com](https://shumai-data.com) — register, claim the trial coupon in the console, activate inside the app |
| 📦 **Download** | [GitHub Releases](https://github.com/shumai-data/datazhagu/releases) · [Gitee releases](https://gitee.com/esther2026/esther-official-resources/releases) — running it requires a license; the trial is claimed at the step above |
| 📚 **Documentation** | [English manual](docs/en/index.md) · [中文说明书](docs/zh/index.md) · [FAQ](docs/en/12-faq.md) |
| 🐛 **Support & feedback** | [Open a ticket](https://shumai-data.com) from your account — reaches support directly |
| 📮 **Business & licensing** | [support@shumai-data.com](mailto:support@shumai-data.com) |

---

## Why column-level

Table-level lineage tells you that two tables are related. It cannot answer the two questions people actually ask: *which reports break if I drop this column*, and *why is this number wrong*. DataZhagu resolves each **source column** to each **target column**, keeps the transformation as an edge attribute, and traverses on the server side so depth is not limited by the browser.

![Column-level edges](docs/en/assets/04-hello-lineage.png)

*A derived column carries its expression as an edge — `price * qty` is visible on the edge itself, not lost inside the script.*

---

## Lineage core

- **Column-level edges with 9 types** — direct, transform, aggregation, filter, join and more; each edge keeps its expression, so a derived column explains itself.
- **30 SQL dialects, auto-detected** — MySQL, PostgreSQL, Oracle, SQL Server, Snowflake, H2 … plus Dameng, Kingbase, Oscar, HighGo, GBase, OceanBase and GaussDB.
- **Deep procedural parsing** — PL/SQL, PL/pgSQL, T-SQL and MySQL: local variables, cursors, control flow (`IF`/`LOOP`), triggers (`NEW`/`OLD`), cross-procedure calls; T-SQL covers all six `EXEC` forms, `INSERT..EXEC`, `PIVOT`/`UNPIVOT`, TVFs, `SELECT INTO` and temp tables.
- **ETL jobs, not just SQL** — Kettle (`.ktr`/`.kjb`), SSIS (`.dtsx`), DataX (JSON), Informatica PowerCenter (XML) and dbt; transformation steps and column lineage merged into a single graph. Regression-tested against all 355 jobs in the official Kettle sample repository.
- **Server-side traversal** — query by direction, depth, edge type and endpoint: upstream tracing, downstream impact, "ultimate sources" and "final destinations", without loading the whole graph into the browser.
- **Metadata pipelines** — two ingestion sources (live data-source connections and SQL script packages); diff-based merging adds, updates and removes assets so dropped tables leave no residue; run logs, error summaries and lineage snapshots per run.
- **Data quality engine** — rules bound to assets by policy, scheduled runs, asynchronous execution, Webhook alerts, row-level sampling and reference-dataset comparison; 14+ dialects.
- **AI assistant and MCP** — built-in Q&A and lineage diagnosis over your own OpenAI-compatible endpoint (DeepSeek, Qwen, …), plus an MCP server so Claude Desktop or Cursor can query lineage directly.
- **Three surfaces** — Web UI with developer API docs, REST API with Swagger, and a CLI.

---

## Quick start (desktop)

Windows installer, Personal / Personal Plus. Four steps, no sign-in to launch:

```text
1. Trial license  register at shumai-data.com → console "My Coupons" → claim the
                  30-day full-feature coupon → place the ¥0 order; the license
                  is issued automatically
2. Install        download DataZhagu-setup-personal[-_plus]-<version>.exe from
                  the console → double-click, launch
3. Fingerprint    the activation guide shows a 64-bit machine fingerprint; paste
                  it in the console under "License Management" and download the
                  bundle (.epkg_bundle, bound to that machine only)
4. Import         import the bundle on the app's "License Management" page —
                  effective immediately, no restart
```

## Quick start (server)

```bash
pip install esther                # Python >= 3.10
uvicorn esther.main:app --host 0.0.0.0 --port 8000
# open http://<server-ip>:8000 — initial account admin / admin123
esther-cli license fingerprint    # activate through the same console flow
```

Full deployment, configuration and licensing: [Install & Licensing](docs/en/02-install-licensing.md) · [Quick Start](docs/en/03-quick-start.md) · [Configuration](docs/en/11-configuration.md).

---

## Editions & licensing

| Edition | Shape | Notes |
|---|---|---|
| Personal / Personal Plus | Single-user desktop | Local only; launch and go |
| Enterprise | Server deployment | `pip install esther`, Web UI + REST API |

- Every license is **fingerprint-bound, one machine per license**. To move machines, export the unbind credential from the client, release the seat in the console, then activate on the new machine (3 times per year, 30 days apart).
- The 30-day trial is full-feature; no credit card needed.

**About this repository.** It distributes **release binaries and documentation only** — the product source code is not published here, and the binaries are **commercial software**, not open source. Redistribution of installers or license bundles requires written permission. Documentation in this repository may be quoted or linked with attribution; it may not be republished commercially. See [LICENSE](LICENSE) for the terms that apply here.

---

## Documentation map

| # | Chapter | # | Chapter |
|---|---|---|---|
| 01 | [Overview](docs/en/01-overview.md) | 08 | [IDE plugins](docs/en/08-ide-plugin.md) |
| 02 | [Install & licensing](docs/en/02-install-licensing.md) | 09 | [REST API](docs/en/09-rest-api.md) |
| 03 | [Quick start](docs/en/03-quick-start.md) | 10 | [CLI](docs/en/10-cli.md) |
| 04 | [Lineage](docs/en/04-lineage.md) | 11 | [Configuration](docs/en/11-configuration.md) |
| 05 | [Metadata pipelines](docs/en/05-metadata-pipelines.md) | 12 | [FAQ](docs/en/12-faq.md) |
| 06 | [ETL jobs](docs/en/06-etl.md) | 13 | [Support](docs/en/13-support.md) |
| 07 | [AI & MCP](docs/en/07-ai-mcp.md) | | |

<details>
<summary><b>What's new in v0.15</b></summary>

- **ETL tool lineage** — Kettle, SSIS, DataX, Informatica PowerCenter and dbt job files now produce column-level lineage inside the job, regression-tested against 355 real Kettle jobs.
- **AI assistant** — pluggable model endpoints (OpenAI-compatible, DeepSeek, Qwen) for Q&A and lineage diagnosis.
- **Built-in MCP server** — token-managed MCP endpoint so Claude Desktop or Cursor can query lineage directly.
- **Data quality engine** — rules bound to assets by policy, scheduled runs, Webhook alerts, row-level sampling.
- **Deep T-SQL enhancements** — six `EXEC` forms, `INSERT..EXEC`, cursor lifecycles, `TRY`/`CATCH`, `PIVOT`/`UNPIVOT`, TVFs, `SELECT INTO` and temp tables.

</details>

---

## Repository layout

```text
datazhagu/
├── README.md                        # Home (English)
├── README.zh.md                     # Home (Chinese)
├── LICENSE                          # Repository license and terms of use
└── docs/
    ├── en/                          # English manual, 13 chapters + screenshots
    ├── zh/                          # Chinese manual, 13 chapters + screenshots
    └── SUMMARY.md                   # Chapter index
```

---

## Support

- **All product support — presales, demo, trial, licensing, pricing, bugs and feature requests**: submit a ticket from your account at [shumai-data.com](https://shumai-data.com). It reaches support directly, and a licensed account gets a faster response.
- **When reporting a wrong lineage or a parse error**, please include the **SQL text, the dialect, and expected vs. actual result** — masked names are fine as long as the structure (tables, columns, statement shape) is intact, otherwise the case cannot be reproduced.
- **Business, OEM and licensing**: [support@shumai-data.com](mailto:support@shumai-data.com).

---

**DataZhagu™** — column-level lineage for people who have to answer "why is this number wrong".
