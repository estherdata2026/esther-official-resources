# 4. 数据血缘分析（核心功能）


### 4.1 什么是列级血缘

给定一段 SQL，DataZhagu 提取出"**哪个列的数据流向了哪个列**"以及"**中间发生了什么**"。例如：

```sql
INSERT INTO report (id, total)
SELECT order_id, price * qty
FROM orders;
```

DataZhagu 生成如下血缘：

```text
┌──────────────┐                     ┌──────────────┐
│    orders    │                     │    report    │
│──────────────│                     │──────────────│
│  order_id    │───────DIRECT──────▶ │      id      │
│    price     │──┐                  │──────────────│
│     qty      │──┘──TRANSFORM ●𝑓──▶ │     total    │
│              │        price*qty    └──────────────┘
└──────────────┘
```

- `orders.order_id` **原样**写入 `report.id` → 灰色实线 `DIRECT`
- `report.total` 由 `price * qty` **计算**而来 → 紫色虚线 `TRANSFORM`，连线上的 `𝑓` 徽章悬停即可查看表达式

表级血缘（表 → 表）由列血缘自动归组得到，无需额外配置。

### 4.2 三种分析入口

| | Web UI 分析页 | REST API | CLI |
|---|---|---|---|
| **入口** | 导航"SQL血缘" | `POST /api/analyze` | `esther-cli.exe analyze` |
| **适合** | 交互式探索、看图 | 与自有系统集成、批量调用 | 脚本化、CI、离线分析 |
| **输入** | SQL 文本 + 方言 | SQL + 方言 + 可选表结构 | SQL 文本或 `.sql` 文件 |
| **输出** | 交互式图谱 + 数据表 + JSON | JSON（同 UI 的 JSON 标签页） | JSON 或命令行表格 |
| **详见** | 第 3 章 | 第 9 章 | 第 10 章 |

三者共享同一套解析引擎，结果结构完全一致。

### 4.3 支持的 SQL 方言

DataZhagu 支持 **30 种** SQL 方言。常用别名（如 `pg`、`mysql`）也可作为方言标识传入。

**国际主流数据库**

| 数据库 | 方言标识 | 常用别名 |
|--------|----------|----------|
| MySQL | `mysql` | `mariadb`、`tidb` |
| PostgreSQL | `postgres` | `postgresql`、`pg`、`opengauss` |
| Oracle | `oracle` | `oracledb` |
| SQL Server (T-SQL) | `tsql` | `sqlserver`、`mssql` |
| IBM DB2 | `db2` | |
| SAP HANA | `hana` | `saphana` |
| Sybase ASE | `sybase` | `ase` |
| Informix | `informix` | |
| Teradata | `teradata` | `td` |
| SQLite | `sqlite` | `sqlite3` |
| ClickHouse | `clickhouse` | `ch` |
| Presto | `presto` | `prestodb`、`prestosql` |
| Trino | `trino` | |
| Hive | `hive` | `hiveql` |
| Spark / Databricks | `spark` | `sparksql`、`databricks`、`delta` |
| Amazon Redshift | `redshift` | |
| Apache Doris | `doris` | `apachedoris` |
| StarRocks | `starrocks` | |
| DuckDB | `duckdb` | |
| Snowflake | `snowflake` | `snowflakedb` |
| H2 | `h2` | `h2db` |
| MonetDB | `monetdb` | `monet` |

**信创 / 国产数据库**

| 数据库 | 方言标识 | 常用别名 |
|--------|----------|----------|
| 达梦 DM | `dameng` | `dm`、`dm7`、`dm8` |
| 人大金仓 KingbaseES | `kingbase` | `kingbasees`、`kes` |
| 神通 Oscar | `oscar` | `shentong` |
| 瀚高 HighGo | `highgo` | |
| 南大通用 GBase | `gbase` | `gbase8s`、`gbase8a` |
| OceanBase（MySQL 模式） | `oceanbase` | `ob`、`oceanbase_mysql` |
| OceanBase（Oracle 模式） | `oceanbase_oracle` | |
| GaussDB | `gaussdb` | |

**方言自动检测**：方言选择"自动检测"（或传 `auto`）时，DataZhagu 先按 SQL 关键词指纹缩小候选，再尝试逐个解析、以"解析错误最少者"当选。对混合来源的历史 SQL 脚本尤其有用。

> 各版本实际可用方言以产品内方言下拉框或 `GET /api/dialects` 接口返回为准。

### 4.4 可分析的 SQL 范围

**查询与 DML**

- `SELECT`（含子查询、相关子查询、递归 CTE、窗口函数）
- `INSERT INTO … SELECT`、`UPDATE … SET`、`DELETE`、`MERGE`
- `UNION / UNION ALL`
- Hive/Spark 的 `LATERAL VIEW`、ClickHouse 的 `ARRAY JOIN`

**建表与视图**

- `CREATE TABLE AS SELECT`（CTAS）、`CREATE VIEW AS SELECT`、物化视图
- DDL 中的表结构会被自动提取，用于列消歧与 `SELECT *` 展开
- `ALTER TABLE … RENAME` 产生"重命名"血缘

**CTE 与临时表**

- `WITH` 子句（CTE）单独成卡，逐层展开
- 临时表（T-SQL `#temp`、`CREATE TEMP TABLE`）正常追踪

**存储过程 / 函数 / 包**（深度解析）

- 支持 Oracle PL/SQL（匿名块、命名过程、包）、PostgreSQL PL/pgSQL、SQL Server T-SQL（含 `GO` 批处理）、MySQL 存储过程
- 追踪**局部变量**赋值流转、**游标**（`DECLARE` / `FETCH INTO`）、`IF / LOOP / FOR` 控制流中的 DML
- **跨过程调用**：`CALL proc_b(...)` 的数据流会接续传递
- **动态 SQL 检测**：`EXECUTE IMMEDIATE`、`sp_executesql`、`PREPARE` 等动态构造的 SQL 无法静态展开，DataZhagu 会给出 `DYNAMIC_SQL` 警告并将相关节点置信度标记为 0.3

**触发器**

- 触发器采用三层模型：①源表 → 触发器函数的**绑定边**（`⚡` 徽章，悬停显示 `BEFORE INSERT FOR EACH ROW` 等事件信息）；②函数体内 `NEW.col / OLD.col` → 目标表的**数据流**；③体内 DML 的 WHERE 条件 → 目标容器的**过滤边**

**文件与导入导出**

- `COPY … TO / FROM '文件'` 产生表 ↔ 文件节点的血缘，文件卡片上标注路径、格式（CSV/PARQUET/JSON 等）、分隔符与导入/导出方向

### 4.5 读懂血缘图

#### 卡片（容器）

血缘图按"容器"归组：每张表 / 视图 / CTE / 存储过程等渲染为一张卡片，卡片内列出其列、参数、变量。不同容器类型用不同颜色区分：

| 卡片类型 | 示例 | 颜色 |
|----------|------|------|
| 表 TABLE | `orders` | 蓝色 |
| 视图 VIEW | `user_view` | 青色 |
| 物化视图 | `mv_sales` | 深青色 |
| CTE | `recent` | 绿色 |
| 子查询 | `(SELECT …) s` | 紫色 |
| 临时表 | `#temp` | 灰蓝色 |
| 存储过程 / 函数 | `sp_update` | 深紫色 |
| 文件 | `orders.dat` | 棕色 |
| 游标 / 匿名块 / 事件 | `c`、`BEGIN…END`、`CREATE EVENT` | 橙 / 灰 / 青 |

#### 卡片内条目

每个列条目可携带：数据类型、主键（PK）/ 外键（FK）/ 分区键（P）/ 分布键（D）徽章、参数方向（IN/OUT/INOUT/RETURN）、**置信度百分比**，以及计算列的 `𝑓` 表达式徽章。

#### 边类型（9 种）

| 类型 | 含义 | 线型 | 徽章（悬停内容） |
|------|------|------|------------------|
| `DIRECT` | 值原样传递 | 灰色实线 | — |
| `TRANSFORM` | 一对一计算（`price * qty`） | 紫色虚线 | `𝑓`（表达式） |
| `AGGREGATION` | 多对一聚合（`SUM(x) GROUP BY …`） | 橙色双线 | `Σ`（表达式 + 分组） |
| `UNION` | 多源合并 | 青色波纹线 | — |
| `JOIN` | 两表关联条件（列 ↔ 列） | 绿色点划线 | `⋈`（`ON` 条件） |
| `FILTER` | 过滤条件（列 → 表卡片） | 红色点线 | `⊳`（`WHERE` 条件） |
| `RENAME` | 表/列重命名 | 紫色长虚线 | 文字"重命名" |
| `TRIGGER` | 触发绑定（表卡片 → 触发器卡片） | 琥珀色虚线 | `⚡`（事件信息） |
| `BRANCH` | 分支执行路径 | 黄色 | — |

页面上可打开 **图例** 弹层随时对照线型与颜色。

#### 结构关系（细线）

除数据流外，外键（FOREIGN_KEY）、同义词（SYNONYM_OF）、分区（PARTITION_OF）等**结构性关系**以半透明细线渲染，与数据流边明显区分。

#### 置信度

| 值 | 含义 |
|----|------|
| 100% | 来自 DDL 定义或显式列清单，确定 |
| 80% | 由 FROM 子句推断的表列 |
| 70% | 分支（IF/CASE）中的 SQL |
| 30% | 涉及动态 SQL，静态分析无法展开 |
| 0% | 占位列名（如 `INSERT` 无列清单时） |

#### 警告（Warnings）

解析过程产生的提示按严重度分级，点击警告可**定位到 SQL 原文对应位置**：

| 警告码 | 含义 |
|--------|------|
| `PARSE_ERROR` | 某条语句解析失败，该语句血缘可能缺失 |
| `RESOLVE_ERROR` | 某条语句未能生成完整血缘 |
| `DYNAMIC_SQL` | 检测到动态 SQL，相关血缘置信度 0.3 |
| `GOTO_UNCERTAINTY` | 过程中存在 GOTO，无法静态确定某 DML 是否执行，已保守标记 |

### 4.6 图交互与血缘查询

**交互总约定**：点击节点 / 卡片只做**选中与高亮**，不自动触发查询；血缘查询由工具条按钮或右键菜单显式发起。

#### 选中与全路径高亮

- **单击某个列 / 卡片标题**：沿当前图**透传高亮经过它的全部路径**——上游来路与下游去向的全部边点亮，其余淡出；
- **单击某条连线或徽章**：高亮该边及其两端的上下游链路，同时 SQL 编辑器自动选中并高亮产生该边的 SQL 片段；
- **悬停徽章**（`𝑓` `Σ` `⊳` `⋈` `⚡`）：弹出表达式 / 条件 / 事件详情。

#### 血缘查询工具条

| 控件 | 效果 |
|------|------|
| **方向：上游 / 下游 / 双向** | 以选中节点为起点，向指定方向在服务端遍历血缘（右键菜单提供同样三项） |
| **深度** | 数字输入框；默认自动走到底并显示实际可达的最大深度，输入数字即按深度裁剪 |
| **简化血缘：表级 / 列级** | 一键切换图密度——**列级**（默认）显示列级血缘，**表级**只保留表 / 视图级关系 |
| **自定义（类型过滤）** | 按节点类型（表 / 视图 / 过程 / CTE …）与边类型勾选图中显示的内容；可显示孤立节点；可一键重置。数据链两端的源头 / 输出容器不会被省略，保证链路完整可读 |
| **⇤ 最上游来源 / ⇥ 最终去向** | 端点追溯：从选中节点沿数据流走到头，只保留起点与最终源头 / 最终汇点，中间流经全部省略 |
| **重置** | 回到初始视图（恢复列级简化、清除选中与查询） |
| **全屏** | 画布全屏查看大图 |

**方向遍历语义**：方向查询只沿**数据流边**（直接传递 / 转换 / 聚合 / 联合）遍历；关联（JOIN）、过滤条件（FILTER）等条件连线仅作展示，不参与方向追溯——保证结果只包含真实数据流。"双向"为上游与下游两个方向独立遍历的并集。

#### 表格标签页

"表格"标签以 Excel 式二维网格查看本次分析的完整结果：

- **血缘关系**数据集：每条边一行，列出源对象 / 源列 / 目标对象 / 目标列 / 边类型 / 转换表达式 / 置信度；
- **节点**数据集：名称 / 类型 / FQN / 所属容器 / 数据类型 / 置信度等；
- 支持排序、表头筛选、分页（默认 100 行 / 页）与单元格复制；
- **导出 CSV**：按当前筛选与排序结果导出。

> 表格始终展示本次分析的完整结果，不随血缘图上的查询镜头（方向 / 深度 / 类型过滤）变化。

### 4.7 上游溯源与下游影响分析

这是血缘图谱的持久化形态，解决"改这一列，影响谁"的问题：

1. **建立持久血缘**：通过**元数据采集任务**（第 5 章）把数据源元数据与 SQL 脚本中的血缘保存进内置图数据库（Kuzu），并在每次有效变更后生成**血缘快照**。
2. **查看与查询**：进入任意数据资产的详情页，打开 **血缘** 页签。查询工具条与分析页完全一致（方向 / 深度 / 端点追溯 / 类型过滤），以该资产为起点做服务端遍历；库 / 模式级资产没有单一起点，直接展示整图并统计"血缘对象 N"。
3. **快照对比**：每次有效变更生成新的血缘版本，可对比不同采集版本之间的血缘差异。
4. **多跳遍历**：溯源 / 影响分析默认不限深度（深度无硬性上限），可通过 API 的 `depth` 参数控制（见 [9.2](#92-血缘查询接口需登录-token)）。

> 分析页（第 3 章）与持久血缘的关系：分析页是即席沙箱，不写入图数据库；采集任务产生的血缘才持久保存并参与跨对象溯源。

### 4.8 元数据辅助：让血缘更准

三种方式为解析器提供表结构信息，提升准确率：

| 方式 | 操作 | 解决的问题 |
|------|------|-----------|
| **内联表结构** | 调用 API 时在 `table_schemas` 中传入表结构 | `SELECT *` 按真实列展开；同名列消歧 |
| **粘贴 DDL** | SQL 中直接包含 `CREATE TABLE` 语句 | 同上，且无需额外参数 |
| **元数据采集** | 配置数据源或 SQL 脚本包后运行采集任务 | 全库规模化解析，视图定义穿透（视图 → 视图 → 表逐层展开） |

示例——`table_schemas` 用法见 [9.1](#91-分析接口)。

### 4.9 MyBatis ORM 血缘

SQL 之外，DataZhagu 还能直接解析 **MyBatis Mapper XML**，把 `<select>` / `<insert>` / `<update>` / `<delete>` 等映射语句中的 SQL 提取为列级血缘——Mapper 文件里的数据流转不再是黑盒。

**命令行入口**

```bash
# 整文件分析（table 输出，含语句概览）
esther-cli.exe orm analyze --file UserMapper.xml

# 指定语句、输出 JSON
esther-cli.exe orm analyze -f UserMapper.xml --statement getUser --format json
```

| 参数 | 说明 |
|------|------|
| `--file / -f` | Mapper XML 文件（必填） |
| `--framework` | ORM 框架，当前支持 `mybatis`（默认） |
| `--dialect / -d` | 语句 SQL 使用的方言，默认 `mysql` |
| `--statement / -s` | 语句 id 过滤（精确匹配，可重复传入，如 `getUser#selectKey`） |
| `--format` | `json` 或 `table`（默认） |

- table 输出包含**语句概览**（statement_id / 类型 / database_id / 置信度 / 使用的方言与标签）与节点 / 边 / 警告；
- ORM 血缘与 SQL 血缘**同构**（同一套节点 / 边模型与图谱交互），受 license `orm` 特性门禁；未授权时明确报错并引导（退出码 3）；
- 完整参数说明见 [10.3](#103-orm-血缘mybatis-mapper-xmlorm-analyze)。

---
