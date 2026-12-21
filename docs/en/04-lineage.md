# 4. Data Lineage Analysis (Core Feature)


### 4.1 What column-level lineage is

Given a piece of SQL, DataZhagu extracts *which column flows into which column* and *what happens along the way*. For example:

```sql
INSERT INTO report (id, total)
SELECT order_id, price * qty
FROM orders;
```

DataZhagu produces:

![orders → report lineage: order_id passes straight to id, price and qty are computed into total](assets/04-hello-lineage.png)

- `orders.order_id` passes **unchanged** into `report.id` → gray solid `DIRECT` edge
- `report.total` is **computed** from `price * qty` → purple dashed `TRANSFORM` edge; hover the `𝑓` badge to see the expression

Table-level lineage (table → table) is derived automatically by grouping columns.

### 4.2 Three ways to run an analysis

| | Web UI analysis page | REST API | CLI |
|---|---|---|---|
| **Entry** | "SQL Lineage" nav item | `POST /api/analyze` | `esther-cli.exe analyze` |
| **Best for** | Interactive exploration | Integration, batch calls | Scripting, CI, offline analysis |
| **Input** | SQL text + dialect | SQL + dialect + optional schemas | SQL text or a `.sql` file |
| **Output** | Interactive graph + data table + JSON | JSON (same as the UI's JSON tab) | JSON or terminal tables |
| **See** | Chapter 3 | Chapter 9 | Chapter 10 |

All three share the same parsing engine and produce identical result structures.

### 4.3 Supported SQL dialects

DataZhagu supports **31** SQL dialects. Common aliases (e.g. `pg`, `mysql`) are accepted as dialect identifiers.

**International databases**

| Database | Dialect ID | Aliases |
|----------|-----------|---------|
| MySQL | `mysql` | `mariadb`, `tidb` |
| PostgreSQL | `postgres` | `postgresql`, `pg`, `opengauss` |
| Oracle | `oracle` | `oracledb` |
| SQL Server (T-SQL) | `tsql` | `sqlserver`, `mssql` |
| IBM DB2 | `db2` | |
| SAP HANA | `hana` | `saphana` |
| Sybase ASE | `sybase` | `ase` |
| Informix | `informix` | |
| Teradata | `teradata` | `td` |
| SQLite | `sqlite` | `sqlite3` |
| ClickHouse | `clickhouse` | `ch` |
| Presto | `presto` | `prestodb`, `prestosql` |
| Trino | `trino` | |
| Hive | `hive` | `hiveql` |
| Spark / Databricks | `spark` | `sparksql`, `databricks`, `delta` |
| Amazon Redshift | `redshift` | |
| Apache Doris | `doris` | `apachedoris` |
| StarRocks | `starrocks` | |
| DuckDB | `duckdb` | |
| Snowflake | `snowflake` | `snowflakedb` |
| H2 | `h2` | `h2db` |
| MonetDB | `monetdb` | `monet` |

**Chinese domestic (Xinchuang) databases**

| Database | Dialect ID | Aliases |
|----------|-----------|---------|
| Dameng DM | `dameng` | `dm`, `dm7`, `dm8` |
| KingbaseES | `kingbase` | `kingbasees`, `kes` |
| ShenTong Oscar | `oscar` | `shentong` |
| HighGo | `highgo` | |
| GBase 8a | `gbase8a` | |
| GBase 8s | `gbase8s` | |
| OceanBase (MySQL mode) | `oceanbase` | `ob`, `oceanbase_mysql` |
| OceanBase (Oracle mode) | `oceanbase_oracle` | |
| GaussDB | `gaussdb` | |

> The authoritative list of dialects available in your build is the in-product dropdown or `GET /api/dialects`.

### 4.4 What SQL can be analyzed

**Queries & DML**

- `SELECT` (subqueries, correlated subqueries, recursive CTEs, window functions)
- `INSERT INTO … SELECT`, `UPDATE … SET`, `DELETE`, `MERGE`
- `UNION / UNION ALL`
- Hive/Spark `LATERAL VIEW`, ClickHouse `ARRAY JOIN`

**Tables & views**

- `CREATE TABLE AS SELECT` (CTAS), `CREATE VIEW AS SELECT`, materialized views
- DDL schemas are extracted automatically for column disambiguation and `SELECT *` expansion
- `ALTER TABLE … RENAME` produces "rename" lineage

**CTEs & temp tables**

- `WITH` clauses (CTEs) render as their own cards, expanded layer by layer
- Temp tables (T-SQL `#temp`, `CREATE TEMP TABLE`) are tracked normally

**Stored procedures / functions / packages** (deep parsing)

- Oracle PL/SQL (anonymous blocks, named procedures, packages), PostgreSQL PL/pgSQL, SQL Server T-SQL (including `GO` batches), MySQL stored procedures
- Tracks **local variables**, **cursors** (`DECLARE` / `FETCH INTO`), and DML inside `IF / LOOP / FOR` control flow
- **Cross-procedure calls**: data flow through `CALL proc_b(...)` is threaded through
- **Dynamic SQL**: dynamic SQL that can be statically reconstructed is expanded automatically — e.g. Oracle `EXECUTE IMMEDIATE '…'` (a literal, or a variable previously assigned a literal), SQL Server `EXEC sp_executesql @s` / `EXEC(@s)` (`@s` assigned from a literal), and similar. Parts that cannot be statically reconstructed may produce no lineage and surface in warnings (e.g. `PARSE_FAILED`, `PARSE_ERROR`)

**Triggers**

- Three-layer model: ① a **binding edge** from the source table to the trigger function (⚡ badge; hover shows e.g. `BEFORE INSERT FOR EACH ROW`); ② **data flow** from `NEW.col / OLD.col` in the body to target tables; ③ **filter edges** from the body DML's WHERE clause to the target container

**Files & import/export**

- `COPY … TO / FROM 'file'`, `LOAD DATA` and similar produce table ↔ file lineage; the file card shows the file path, and the edge direction reflects data flow (file → table is import, table → file is export)

### 4.5 How to read the lineage graph

#### Cards (containers)

The graph groups by "container": each table / view / CTE / procedure renders as one card listing its columns, parameters and variables, color-coded by type:

| Card type | Example | Color |
|-----------|---------|-------|
| Table | `orders` | Blue |
| View | `user_view` | Cyan |
| Materialized view | `mv_sales` | Dark cyan |
| CTE | `recent` | Green |
| Subquery | `(SELECT …) s` | Purple |
| Temp table | `#temp` | Gray-blue |
| Procedure / function | `sp_update` | Deep purple |
| File | `orders.dat` | Brown |
| Cursor / anonymous block / event | `c`, `BEGIN…END`, `CREATE EVENT` | Orange / gray / cyan |

#### Card entries

Each column entry may carry: data type, primary key (PK) / foreign key (FK) / partition key (P) / distribution key (D) badges, parameter direction (IN/OUT/INOUT/RETURN), a **confidence percentage**, and the `𝑓` expression badge for computed columns.

![Card entries: PK/FK/partition/distribution badges, confidence and expression badges](assets/04-card-badges.png)

#### Edge types (8)

| Type | Meaning | Line style | Badge (hover content) |
|------|---------|-----------|-----------------------|
| `DIRECT` | Value passed unchanged | Gray solid | — |
| `TRANSFORM` | 1:1 computation (`price * qty`) | Purple dashed | `𝑓` (expression) |
| `AGGREGATION` | N:1 aggregation (`SUM(x) GROUP BY …`) | Orange dashed | `Σ` (expression) |
| `UNION` | Multi-source merge | Cyan dashed | — |
| `JOIN` | Join condition (column ↔ column) | Green dash-dot | `⋈` (`ON` condition) |
| `FILTER` | Filter condition (column → table card) | Red dotted | `⊳` (`WHERE` condition) |
| `RENAME` | Table/column rename | Violet long dash | `R` (rename) |
| `TRIGGER` | Trigger binding (table card → trigger card) | Amber dashed | `⚡` (event info) |

Control flow is no longer a separate edge type: branches (IF/ELSE, MERGE branches, etc.) overlay a `⧖` badge on the corresponding edge, exception handlers overlay `⚠`, and loops show the `WHILE` condition in the hover tooltip.

Open the **Legend** popover on the page to compare line styles and colors at any time.

#### Structural relations (thin lines)

Besides data flow, foreign keys (FOREIGN_KEY) overlay as translucent thin lines with an `FK` badge, clearly distinct from data-flow edges.

#### Confidence

| Value | Meaning |
|-------|---------|
| 100% | DDL-defined or explicit column list — certain |
| 0% | Placeholder column name (e.g. `INSERT` without a column list) |
| Values between 0% and 100% | Varying degrees of inference (e.g. 80% for schema-assisted inference, 50% for uncertain sources) |

In all cases the percentage shown next to the node in the graph is authoritative.

#### Warnings

Parse-time notices are graded by severity; clicking a warning **locates it in the SQL source**:

| Code | Meaning |
|------|---------|
| `PARSE_ERROR` | A statement failed to parse; its lineage may be missing |
| `PARSE_FAILED` | A statement contains unsupported syntax and was parsed in a degraded mode or skipped |
| `RESOLVE_ERROR` | A statement could not produce complete lineage |
| `UNSUPPORTED_SYNTAX` | A statement uses unsupported syntax; lineage may be incomplete |
| `DIALECT_PARTIAL` | The statement uses partially supported dialect features; results may be incomplete |
| `SUSPECTED_TYPO` | Suspected SQL keyword typo (a common cause of empty results) |
| `GOTO_UNCERTAINTY` | A GOTO makes static determination impossible; conservatively marked |

> Dynamic SQL inside stored procedures / function bodies that cannot be statically reconstructed is recorded as `DYNAMIC_SQL` during metadata extraction, but is not guaranteed to surface on every analysis.

### 4.6 Graph interactions & lineage queries

**Interaction model**: clicking a node / card only **selects and highlights** it — queries are never triggered automatically. Lineage queries start explicitly from the toolbar buttons or the right-click menu.

#### Selection & full-path highlighting

- **Click a column / card title**: highlights **every path that passes through it** in the current graph — all upstream origins and downstream targets light up, the rest fades.
- **Click an edge or badge**: highlights that edge plus its upstream/downstream chains, and the SQL editor selects the fragment that produced the edge.
- **Hover a badge** (`𝑓` `Σ` `⊳` `⋈` `⚡`): popup with the expression / condition / event details.

![Hovering an edge badge shows the expression, with the matching SQL fragment highlighted in the editor](assets/04-edge-tooltip.png)

#### Lineage query toolbar

| Control | Effect |
|---------|--------|
| **Direction: Upstream / Downstream / Both** | Traverses lineage server-side from the selected node in the chosen direction (also available in the right-click menu); always runs to the end |
| **+ incremental expand** | A `+` on either side of a node / column means more neighbours exist beyond the current view in that direction; click to merge more lineage from that node one-way. When results are too large the server truncates at a layer boundary and shows a banner |
| **Simplified lineage: Table / Column** | One-click graph density: **Column** (default) shows column-level lineage, **Table** keeps only table / view level relations |
| **Custom (type filter)** | Choose which node types (table / view / procedure / CTE / …) and edge types are shown; optionally keep isolated nodes; one-click reset. Containers at both ends of a chain (origins / outputs) are never omitted, keeping chains readable |
| **⇤ Furthest origins / ⇥ Final destinations** | Endpoint tracing: keep only the start node plus the ultimate sources / sinks, omitting everything passed through |
| **Reset** | Back to the initial view (restores column-level simplification, clears selection and queries) |
| **Fullscreen** | View large graphs full-screen |
| **🔍 Find (Ctrl+F)** | Search table / column names on the canvas and jump to matches, sharing navigation with the left metadata tree |

**Traversal semantics**: direction queries traverse only **data-flow edges** (direct / transform / aggregation / union); conditional lines such as JOIN and FILTER are display-only and never followed — results contain real data flow only. "Both" is the union of two independent one-direction traversals.

![The Custom type-filter panel open: choose node types and edge types to show](assets/04-filter-panel.png)

#### Table tab

The "Table" tab shows the current result in a spreadsheet-style grid:

- **Lineage relations** dataset: one row per edge — source object / source column / target object / target column / edge type / transform expression / confidence (ETL / ORM analyses also carry source step / source statement columns);
- **Nodes** dataset: name / type / FQN / parent container / data type / confidence, etc.;
- Sorting, per-column filter rows, pagination (100 rows per page by default) and cell copy;
- **Export CSV** — exports rows as currently filtered and sorted.


> The graph, table and JSON tabs show the same currently visible data: direction queries and type filters on the graph apply to the table and JSON too; when results are truncated, the export contains only the part currently shown.

### 4.7 Upstream & downstream analysis: tracing sources, assessing impact

The two core uses of the lineage graph both start by selecting a column or a table card and then asking upstream or downstream:

| Question | Direction | Typical use |
|----------|-----------|-------------|
| **If I change this column, what breaks?** (downstream impact) | Downstream → | Before altering a table, retiring a field or refactoring the warehouse, assess which views, procedures and reports would be affected |
| **Where does this field's data come from?** (upstream tracing) | Upstream ← | When a report number doesn't reconcile or during a compliance audit, trace back layer by layer to the source table and column |

#### Running the query

1. **Click** the target column or card title in the graph (selects only — no query yet);
2. Trigger the query explicitly in one of two ways:

| Entry point | Available queries |
|-------------|-------------------|
| **Toolbar direction buttons** | **Downstream →** / **Upstream ←** / **Both ⇄** |
| **Right-click menu on a node** | The same three, plus **⇤ Furthest origins** / **⇥ Final destinations** (endpoint tracing) |

| Query | What it returns |
|-------|-----------------|
| **Downstream** | Follows data flow from the selected column / table all the way to final outputs — every column and table on the way |
| **Upstream** | Walks the reverse direction to the end — all feeding sources |
| **Both** | The union of two independent one-direction traversals |
| **⇤ Furthest origins** | Endpoint tracing: keeps only the start node plus sources that have nothing upstream of them (in-degree 0); intermediate nodes are omitted |
| **⇥ Final destinations** | Endpoint tracing: keeps only the start node plus sinks that feed nothing else (out-degree 0); intermediate nodes are omitted |

- The starting point can be a **column** or a **table / view card** (card view for the whole table's upstream / downstream).
- Direction queries follow **data-flow edges only** (`DIRECT` / `TRANSFORM` / `AGGREGATION` / `UNION`); conditional lines such as `JOIN` and `FILTER` are display-only and never followed — so "what is affected" always reflects real data flow.
- Queries always run to the end; to limit depth programmatically, use the API's `depth` parameter (see [9.2](#92-lineage-query-endpoints-login-token-required)).
- Endpoint tracing is an independent lens and does not combine with type filters (see [4.6](#46-graph-interactions--lineage-queries)).

![Selecting a column and clicking Downstream: every affected downstream table, view and column](assets/04-downstream-impact.png)

#### Reading the result

- **Direction and edge type first**: `DIRECT` is a straight pass-through; `TRANSFORM` (`𝑓`) and `AGGREGATION` (`Σ`) mean a calculation or aggregation happened — hover the badge to see the exact expression. That is precisely where the "impact" occurs.
- **Switch simplified lineage**: **Table** keeps table / view level relations only, giving a quick list of affected objects; **Column** (default) goes down to columns. Combined with the **Custom** type filter you can show only procedures, only views, etc. (see [4.6](#46-graph-interactions--lineage-queries)).
- **Graph, table and JSON stay in sync**: direction-query results apply to the "Table" and "JSON" tabs too — export CSV from the Table tab to get an affected-object list.
- **When results are large**: if a single query exceeds the threshold (about 300 nodes), the server automatically folds it to 1 hop (use `+` to expand hop by hop); if a result is truncated at a layer boundary, a banner at the top says so and only the returned part is shown.

> On the analysis page, upstream / downstream analysis is based on **the current analysis** (kept in the current user's temporary sandbox in the graph database; it does not enter the asset catalog or project statistics). To **persist** lineage, view it per asset on the asset detail page and keep version records, see [5.9 Asset detail page: lineage by asset](05-metadata-pipelines.md#59-asset-detail-page-lineage-by-asset) and [5.10 Lineage snapshots & change history](05-metadata-pipelines.md#510-lineage-snapshots--change-history).

### 4.8 Metadata assistance: making lineage more accurate

Three ways to feed schema information to the parser:

| Method | How | What it solves |
|--------|-----|----------------|
| **Inline schemas** | Pass `table_schemas` when calling the API | Expands `SELECT *` by real columns; disambiguates same-named columns |
| **Paste DDL** | Include `CREATE TABLE` statements in the SQL | Same, with no extra parameter |
| **Metadata extraction** | Configure a data source or SQL package and run a pipeline | Whole-database parsing with view-definition traversal (view → view → table) |

Example `table_schemas` usage: [9.1](#91-analysis-endpoint).

### 4.9 MyBatis ORM lineage

Beyond SQL, DataZhagu parses **MyBatis Mapper XML** directly, extracting the SQL inside `<select>` / `<insert>` / `<update>` / `<delete>` mapping statements into column-level lineage — data flow hidden inside mapper files is no longer a black box.

**Command-line entry**

```bash
# Analyze a whole file (table output, with a statement overview)
esther-cli.exe orm analyze --file UserMapper.xml

# Selected statements only, JSON output
esther-cli.exe orm analyze -f UserMapper.xml --statement getUser --format json
```

| Parameter | Description |
|-----------|-------------|
| `--file / -f` | Mapper XML file (**required**) |
| `--framework` | ORM framework; currently `mybatis` (default) |
| `--dialect / -d` | Dialect for statement SQL, default `mysql` |
| `--statement / -s` | Statement id filter (exact match, repeatable, e.g. `getUser#selectKey`) |
| `--format` | `json` or `table` (default) |

- The table output includes a **statement overview** (statement_id / kind / database_id / confidence / dialect & tags) plus nodes / edges / warnings;
- ORM lineage is **isomorphic** to SQL lineage (the same node / edge model and graph interactions), gated by the license feature `orm`; unauthorized use fails fast with guidance (exit code 3);
- Full parameter reference: [10.3](#103-orm-lineage-mybatis-mapper-xml-orm-analyze).



---
