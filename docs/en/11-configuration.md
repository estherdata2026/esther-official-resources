# 11. Configuration


The configuration file is `esther.toml` in the program directory; the CLI looks it up in the current working directory automatically. For the authoritative set of options, refer to the shipped `esther.toml` template.

### 11.1 Storage backend

```toml
[storage]
# Storage backend: kuzu (default, embedded, no service needed) or neo4j (server-side graph database)
backend = "kuzu"

# Switch to Neo4j (optional)
# [storage.neo4j]
# uri      = "bolt://localhost:7687"
# user     = "neo4j"
# password = "secret"
# database = "esther"
```

The Kuzu database file path is fixed to `data/esther_kuzu.db` and cannot be configured.

### 11.2 Server port

Default `8000`. Precedence: environment variable `ESTHER_PORT` > the `[server] port` key in the config file. Restart to apply; when the port is taken, the single-machine build falls back automatically (up to +20).

```toml
# [server]
# port = 8080
```

### 11.3 Lineage verifier agent (optional, advanced)

`esther.toml` ships with a reserved **dual-model lineage verification** configuration (`[agents.lineage_verifier]`): two independent LLMs act as predictor and arbiter to spot-check lineage results. It requires the corresponding API keys in environment variables (`DEEPSEEK_API_KEY`, `DASHSCOPE_API_KEY`); regular usage does not need it.

Parameter precedence: CLI arguments > environment variables > `esther.toml` > built-in defaults. Never put plain-text keys in the config file — inject them via environment variables.

---
