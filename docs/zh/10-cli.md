# 10. CLI 参考


命令行工具位于程序目录（Windows 为 `esther-cli.exe`；源码安装时控制台脚本名为 `esther`），适合脚本化批量分析。

### 10.1 分析 SQL（analyze）

```bash
# 直接分析一段 SQL，输出 JSON（默认格式）
esther-cli.exe analyze --dialect mysql --sql "SELECT a.id FROM orders a"

# 自动检测方言，分析 SQL 文件，输出表格
esther-cli.exe analyze --dialect auto --file query.sql --format table

# 指定项目与图数据库路径
esther-cli.exe analyze -d postgres -s "SELECT * FROM t" --project etl --db-path esther.db
```

| 参数 | 说明 |
|------|------|
| `--dialect / -d` | 方言标识（必填），支持 `auto` 及所有别名；检出的方言不在授权白名单内会被拒绝（退出码 3） |
| `--sql / -s` | SQL 文本 |
| `--file / -f` | SQL 文件路径 |
| `--format` | `json`（默认）或 `table` |
| `--project / -p` | 项目名，默认 `default` |
| `--db-path` | Kuzu 图数据库文件路径（指定后结果入库） |
| `--config / -c` | 配置文件路径，默认读取当前工作目录的 `esther.toml` |

### 10.2 导出 OpenLineage 事件（export）

```bash
# START/COMPLETE 事件对写入文件（run 模式，默认）
esther-cli.exe export --dialect mysql --file job.sql --output events.json

# 每个输出数据集一条 DatasetEvent（static 模式）
esther-cli.exe export -d postgres -s "INSERT INTO report SELECT * FROM orders" --mode static

# 自定义 dataset namespace
esther-cli.exe export -d mysql --sql "SELECT 1" --namespace mysql://prod-db:3306
```

| 参数 | 说明 |
|------|------|
| `--dialect / -d` | 方言标识（必填），与 analyze 同口径授权门禁 |
| `--sql / -s` | SQL 文本 |
| `--file / -f` | SQL 文件路径 |
| `--mode` | `run`（默认，START/COMPLETE 事件对，生态兼容）或 `static`（每个输出数据集一条 DatasetEvent） |
| `--namespace` | OpenLineage dataset namespace，默认 `esther://local` |
| `--job-namespace` | run 模式的 job namespace，默认 `esther` |
| `--job-name` | run 模式的 job 名称，默认 `analyze` |
| `--output / -o` | 输出文件路径，省略时写入标准输出 |

> 按 OpenLineage 规范（spec 2-0-2）输出事件；内嵌的 SQL 解析与 analyze 同口径门禁，导出结果数据可自由携带。

### 10.3 ORM 血缘：MyBatis Mapper XML（orm analyze）

```bash
# 整文件分析（table 输出，含语句概览）
esther-cli.exe orm analyze --file UserMapper.xml

# 只看指定语句，输出 JSON
esther-cli.exe orm analyze -f UserMapper.xml --statement getUser --statement getUser#selectKey --format json
```

| 参数 | 说明 |
|------|------|
| `--file / -f` | Mapper XML 文件路径（必填） |
| `--framework` | ORM 框架，当前支持 `mybatis`（默认） |
| `--dialect / -d` | 语句 SQL 使用的方言，默认 `mysql` |
| `--statement / -s` | 语句 id 过滤（精确匹配，可重复传入，如 `getUser#selectKey`） |
| `--format` | `json` 或 `table`（默认） |

table 输出先给出**语句概览**（statement_id / 类型 / database_id / 置信度 / 方言与标签），随后是节点 / 边 / 警告。血缘结果与 SQL 血缘同构，详见 [4.9](#49-mybatis-orm-血缘)；未授权时明确报错并引导（退出码 3）。

### 10.4 其他命令

```bash
esther-cli.exe dialects list        # 列出全部方言与别名
esther-cli.exe project create myprj # 创建项目
esther-cli.exe project list         # 项目列表
esther-cli.exe project export myprj # 导出项目内全部分析结果为 JSON
esther-cli.exe license status       # 查看授权状态
esther-cli.exe license fingerprint  # 输出本机授权指纹
```

### 10.5 退出码

| 退出码 | 含义 |
|--------|------|
| `0` | 成功 |
| `1` | 分析成功但有解析警告；`license status` 检测到授权被拦截时同样返回 |
| `2` | 错误（方言不存在 / 文件缺失 / 格式错误等） |
| `3` | 授权拦截（未授权、授权过期或方言 / 功能不在白名单内） |

---
