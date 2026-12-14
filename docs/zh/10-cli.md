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

### 10.4 入口层闭环血缘（orm entry）

打通 Java 源码树与 mapper XML 的端到端链路：HTTP 端点 → Controller 入参 → mapper 语句参数 → 语句容器 → 输出列 → 响应字段。

```bash
esther-cli.exe orm entry --source src/main/java --mappers src/main/resources/mapper --dialect mysql
```

| 参数 | 说明 |
|------|------|
| `--source / -S` | Java 源码树根目录（必填，递归扫描 Controller / Service） |
| `--mappers / -m` | mapper XML 目录（必填，递归收集） |
| `--dialect / -d` | 语句 SQL 使用的方言，默认 `mysql` |
| `--format` | `json` 或 `table`（默认）；table 输出先给端点概览（endpoint / linked / 入参 / 响应字段）与 coverage 统计 |

### 10.5 其他命令

```bash
esther-cli.exe dialects list        # 列出全部方言与别名
esther-cli.exe project create myprj # 创建项目
esther-cli.exe project list         # 项目列表
esther-cli.exe project export myprj # 导出项目内全部分析结果为 JSON
esther-cli.exe license status       # 查看授权状态
esther-cli.exe license fingerprint  # 输出本机授权指纹
esther-cli.exe license unbind       # 注销本机授权并导出注销凭证（换机用，见下）
esther-cli.exe license epkg a.epkg  # 导入方言扩展包 .epkg（可多个）
```

- **`license unbind`（换机注销）**：注销本机授权并生成注销凭证 JSON（`--out` 可同时写入指定文件）。执行后本机 `esther.lic` 立即失效；需登录官网控制台「我的授权」上传注销凭证完成换机闭环，才能在新机器重新激活。脚本 / 自动化场景可加 `--yes` 跳过二次确认。
- **`license epkg`**：导入与本机指纹绑定的方言扩展包（解密 → 验签 → 版本协商 → 白名单校验，全部通过才落盘 `data/epkg` 持久生效），失败时逐文件给出原因。见 [2.4](02-install-license.md#24-授权license)。

### 10.6 退出码

| 退出码 | 含义 |
|--------|------|
| `0` | 成功 |
| `1` | 分析成功但有解析警告；`license status` 检测到授权被拦截时同样返回 |
| `2` | 错误（方言不存在 / 文件缺失 / 格式错误等） |
| `3` | 授权拦截（未授权、授权过期或方言 / 功能不在白名单内） |

---
