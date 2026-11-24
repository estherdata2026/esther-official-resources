# 8. IDE Plugin Guide


**Shumai Toolkit** is the official Shumai IDE plugin, available for **VS Code** and **JetBrains** IDEs (IntelliJ IDEA / PyCharm etc., 2021.3+): analyze SQL and ETL job files right in the editor, generate column-level lineage graphs and export them as CSV — without switching to the Shumai web UI. Both editions are fully aligned and share the same lineage graph UI; this chapter uses the VS Code edition to describe installation and settings.

### 8.1 Design: connector mode

- The plugin **contains no analysis engine code** — it is a pure connector: all lineage computation happens in the Shumai engine it connects to;
- The plugins are **free downloads** from their respective IDE marketplaces (the JetBrains edition ships as a zip with each release), with no license logic inside;
- All authorization gates live on the **engine side**: the plugin faithfully presents the engine's rejection reasons and guidance instead of failing silently;
- Plugin ↔ engine traffic stays on your machine / intranet: no telemetry, no automatic update checks — SQL and metadata never leave your computer.

### 8.2 Installation

**VS Code edition**

- Search for **Shumai Toolkit** (publisher: shumai) in the VS Code extension marketplace and install with one click;
- Requires VS Code ≥ 1.80;
- A VSIX package is also published with each Shumai release for manual installation (see the download page in the console on our website).

**JetBrains edition (IntelliJ IDEA / PyCharm etc.)**

- The distribution package is a zip (`Shumai Toolkit-<version>.zip`), published with each Shumai release (see the download page in the console on our website);
- Install via `Settings → Plugins → ⚙ → Install Plugin from Disk…`, then restart the IDE;
- Requires a JetBrains IDE ≥ 2021.3.

### 8.3 Connecting to an engine

Two connection modes are supported (setting `shumai.engine.mode`, default `auto`: remote when a server URL is configured, otherwise local):

| Mode | For | Configuration |
|------|-----|---------------|
| **Local** | Shumai desktop installed on this machine (personal_plus edition or above) | Set the engine path `shumai.engine.executablePath` (esther-server.exe; recommended: use the "Shumai Toolkit: Select Engine Program" command to browse — leaving it empty triggers auto-detection of common install locations). The plugin spawns the engine with an isolated data directory (`shumai.engine.dataDir`) and can stop it with "Stop Background Engine" |
| **Remote** | A Shumai server deployed on your intranet | Set the server URL `shumai.engine.url` and store the `estm_` API token assigned by your admin via "Shumai Toolkit: Set Platform API Token" |

Other settings:

| Setting | Default | Description |
|---------|---------|-------------|
| `shumai.language` | `auto` | UI language (auto / Chinese / English) |
| `shumai.engine.startupTimeoutSec` | `30` | Seconds to wait for the local engine to become ready |
| `shumai.analyze.defaultDialect` | `auto` | Fallback dialect (fix a dialect when you know the source system) |
| `shumai.analyze.includeGlobs` | common SQL/ETL extensions | Include patterns for folder analysis |
| `shumai.analyze.excludeGlobs` | `target`, `node_modules`, `.git` | Exclude patterns for folder analysis |
| `shumai.analyze.maxFiles` | `200` | Maximum number of files per folder analysis run |
| `shumai.links.pricing` | empty | Pricing page shown on upgrade-guidance buttons (empty = button hidden, offline-friendly default) |

> **JetBrains edition note**: commands and features are identical to the list above; settings are configured via the IDE's Settings UI. When connected to a business-edition engine, an extra **Data Quality** panel appears (overall score, pass/warn/fail distribution, recent check details).

### 8.4 Commands

| Command | Description |
|---------|-------------|
| **Analyze Selected SQL** (analyzeSelection) | Select a SQL fragment in the editor and generate a column-level lineage graph in one click (editor context menu or command palette `Ctrl+Shift+P`) |
| **Analyze File Lineage** (analyzeFile) | Analyze a whole file: `.sql` goes through SQL analysis; ETL job files such as `.ktr` / `.kjb` / `.dtsx` / `.json` / `.xml` go through ETL analysis (editor context menu / explorer context menu / command palette) |
| **Analyze Folder Lineage** (analyzeFolder) | Batch-scan the selected folder (per include / exclude rules, capped at `maxFiles`) and merge the lineage results |
| **Show Lineage Graph** (showGraph) | Open / reuse the lineage graph panel: grouped nodes, click a column to highlight upstream & downstream, hover for transform expressions, list of parse warnings |
| **Export Lineage CSV** (exportLineageCsv) | Export the current lineage result as a CSV file |
| **Connection Settings** (connectionStatus) | Open the connection QuickPick and reconnect to the engine |
| **Diagnose Engine Connection** (diagnoseConnection) | Step through the diagnosis tree when a connection fails |
| **Stop Background Engine** (stopLocalEngine) | Stop the engine process spawned by the plugin in local mode |
| **Set Analysis Dialect** (setDialect) | Change the default analysis dialect |
| **Select Engine Program** (chooseEnginePath) | Pick the esther-server.exe path via a file dialog |
| **Set Platform API Token** (setPlatformToken) | Store the `estm_` API token for remote mode |

### 8.5 Licensing

- Plugin features show or hide **dynamically according to the engine's license whitelist**: the plugin never judges the license itself — the engine's handshake response is the single source of truth;
- The IDE plugin is an entitlement of the **personal_plus edition and above** (business / OEM editions include it as well; all-modules trial licenses unlock it too);
- When not entitled, the engine returns explicit guidance (upgrade your edition / import a license) and the plugin presents it verbatim, with optional buttons such as "View upgrade options" (the pricing link comes from `shumai.links.pricing`; empty by default, which hides the button);
- Seeing "Shumai engine not found"? Install the Shumai desktop edition first, then point the plugin setting "Engine path" to esther-server.exe.

---
