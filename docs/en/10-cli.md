# 10. CLI Reference


The CLI lives in the program directory (`esther-cli.exe` on Windows; the console script is named `esther` when installed from source) and is suited to scripted batch analysis.

### 10.1 Analyzing SQL (analyze)

```bash
# Analyze a SQL string, JSON output (default format)
esther-cli.exe analyze --dialect mysql --sql "SELECT a.id FROM orders a"

# Auto-detect the dialect, analyze a SQL file, table output
esther-cli.exe analyze --dialect auto --file query.sql --format table

# Specify project and graph DB path
esther-cli.exe analyze -d postgres -s "SELECT * FROM t" --project etl --db-path esther.db
```

| Parameter | Description |
|-----------|-------------|
| `--dialect / -d` | Dialect ID (**required**); supports `auto` and all aliases. A detected dialect outside the license whitelist is rejected (exit code 3) |
| `--sql / -s` | SQL text |
| `--file / -f` | Path to a SQL file |
| `--format` | `json` (default) or `table` |
| `--project / -p` | Project name, default `default` |
| `--db-path` | Kuzu graph database file path (results are persisted when set) |
| `--config / -c` | Config file path; defaults to `esther.toml` in the current working directory |

### 10.2 Exporting OpenLineage events (export)

```bash
# START/COMPLETE event pair written to a file (run mode, default)
esther-cli.exe export --dialect mysql --file job.sql --output events.json

# One DatasetEvent per output dataset (static mode)
esther-cli.exe export -d postgres -s "INSERT INTO report SELECT * FROM orders" --mode static

# Custom dataset namespace
esther-cli.exe export -d mysql --sql "SELECT 1" --namespace mysql://prod-db:3306
```

| Parameter | Description |
|-----------|-------------|
| `--dialect / -d` | Dialect ID (**required**); same license gating as analyze |
| `--sql / -s` | SQL text |
| `--file / -f` | Path to a SQL file |
| `--mode` | `run` (default; START/COMPLETE event pair, ecosystem compatible) or `static` (one DatasetEvent per output dataset) |
| `--namespace` | OpenLineage dataset namespace, default `esther://local` |
| `--job-namespace` | Job namespace in run mode, default `esther` |
| `--job-name` | Job name in run mode, default `analyze` |
| `--output / -o` | Output file path; stdout when omitted |

> Events follow the OpenLineage spec (2-0-2); the embedded SQL parsing is gated like analyze, while the exported result data is free to carry.

### 10.3 ORM lineage: MyBatis Mapper XML (orm analyze)

```bash
# Analyze a whole file (table output, with a statement overview)
esther-cli.exe orm analyze --file UserMapper.xml

# Selected statements only, JSON output
esther-cli.exe orm analyze -f UserMapper.xml --statement getUser --statement getUser#selectKey --format json
```

| Parameter | Description |
|-----------|-------------|
| `--file / -f` | Mapper XML file path (**required**) |
| `--framework` | ORM framework; currently `mybatis` (default) |
| `--dialect / -d` | Dialect for statement SQL, default `mysql` |
| `--statement / -s` | Statement id filter (exact match, repeatable, e.g. `getUser#selectKey`) |
| `--format` | `json` or `table` (default) |

The table output starts with a **statement overview** (statement_id / kind / database_id / confidence / dialect & tags), followed by nodes / edges / warnings. The lineage result is isomorphic to SQL lineage — see [4.9](#49-mybatis-orm-lineage); unauthorized use fails fast with guidance (exit code 3).

### 10.4 Other commands

```bash
esther-cli.exe dialects list        # List all dialects and aliases
esther-cli.exe project create myprj # Create a project
esther-cli.exe project list         # List projects
esther-cli.exe project export myprj # Export all analyses in a project as JSON
esther-cli.exe license status       # Show license status
esther-cli.exe license fingerprint  # Print the machine fingerprint
```

### 10.5 Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Success with parse warnings; also returned when `license status` detects a blocked license |
| `2` | Error (unknown dialect / missing file / bad format) |
| `3` | License blocked (unlicensed, expired, or dialect / feature outside the whitelist) |

---
