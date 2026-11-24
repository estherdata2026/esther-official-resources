# 11. 配置说明


配置文件为程序目录下的 `esther.toml`，CLI 会在当前工作目录自动查找；各配置项以随附的 `esther.toml` 模板为准。

### 11.1 存储后端

```toml
[storage]
# 存储后端：kuzu（默认，嵌入式，无需服务）或 neo4j（服务端图数据库）
backend = "kuzu"

# 切换 Neo4j（可选）
# [storage.neo4j]
# uri      = "bolt://localhost:7687"
# user     = "neo4j"
# password = "secret"
# database = "esther"
```

Kuzu 数据库文件路径固定为 `data/esther_kuzu.db`，不可配置。

### 11.2 服务端口

默认 `8000`。优先级：环境变量 `ESTHER_PORT` > 配置文件 `[server] port`。修改后需重启服务；端口被占用时单机版会自动顺延（最多 +20）。

```toml
# [server]
# port = 8080
```

### 11.3 血缘验证智能体（可选，进阶）

`esther.toml` 中预留了**双模型血缘验证**配置（`[agents.lineage_verifier]`）：由两个独立大模型分别"预测血缘"与"仲裁正确性"，用于对血缘结果做抽样质检。需要在环境变量中注入对应 API Key（`DEEPSEEK_API_KEY`、`DASHSCOPE_API_KEY`），普通使用无需配置。

参数优先级：CLI 参数 > 环境变量 > `esther.toml` > 硬编码默认值；请勿在配置文件中写明文密钥，密钥一律通过环境变量注入。

---
