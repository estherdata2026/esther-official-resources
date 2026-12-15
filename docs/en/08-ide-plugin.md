# 8. IDE Plugin Guide


**DataZhagu Toolkit** is the official DataZhagu IDE plugin, available for **VS Code** and **JetBrains** IDEs (IntelliJ IDEA / PyCharm etc.): analyze SQL and ETL files for column-level lineage, view the lineage graph and export it as CSV right in the editor — without switching to the DataZhagu main interface.

- **Connector mode**: the plugin contains no analysis engine of its own; it hands files to the DataZhagu engine and displays the results;
- **Free download**: the plugin contains no license logic. Whether analysis works depends on the edition of the DataZhagu installed on your machine / intranet — the IDE plugin is an entitlement of **Personal Premium** and above (Business / OEM included; the 30-day trial license unlocks it too);
- **Fully offline**: analysis and queries run locally or inside your intranet, so SQL and metadata never leave your computer; there is no telemetry and no automatic update check.

> **Prerequisite**: DataZhagu desktop (Personal Premium or above) is installed and activated on this machine, or you can reach your company's DataZhagu platform.

### 8.1 Installing the plugin

| Edition | Requirements | How to get it |
|---------|--------------|---------------|
| **VS Code** | VS Code 1.80 or later | Download the `.vsix` from the console Downloads page and install it manually |
| **JetBrains** | IntelliJ IDEA, PyCharm etc. 2021.3 or later | Download the zip from the console Downloads page and install it manually |

**VS Code edition**

1. Download `datazhagu-toolkit-x.x.x.vsix` from the Downloads page in the console on our website.
2. In VS Code, open the Extensions view (the icon in the left sidebar, or `Ctrl+Shift+X`), click the `…` menu at the top right of the view, choose **Install from VSIX…**, select the file, then reload the window when prompted.

   ![Installing DataZhagu Toolkit from a VSIX in VS Code](assets/08-vscode-install.png)

3. After the reload, VS Code automatically opens the DataZhagu Toolkit extension detail page (you can reopen it any time from the Extensions view by clicking **DataZhagu Toolkit**). The left column shows the installed list, the right panel shows the version, quick-start steps, available commands and common issues — this is where you confirm the install and check the version number.

   ![VS Code extension detail page after install — installed list on the left, quick start / commands / troubleshooting on the right](assets/08-vscode-installed.png)

**JetBrains edition**

1. Download the JetBrains zip package from the Downloads page in the console on our website.
2. Open `File → Settings → Plugins → ⚙ (gear) → Install Plugin from Disk…`, select the zip, then restart the IDE.

   ![JetBrains Install Plugin from Disk: select the downloaded zip](assets/08-jb-install.png)

3. After restart, open `Settings → Plugins → Installed`; you should see **DataZhagu Toolkit** in the installed list (version number and publisher), with the Overview / What's New / Reviews tabs visible on the right — the install succeeded.

   ![JetBrains Plugins → Installed tab: DataZhagu Toolkit installed with the detail panel on the right](assets/08-jb-installed.png)

After installation, both editions show the following entry points (another way to confirm everything is in place):

- **VS Code**: two indicators appear at the right of the status bar — engine connection state and the current analysis dialect;
- **JetBrains**: a **DataZhagu Toolkit** submenu appears under `Tools`, a connection widget appears in the status bar, and a **DataZhagu Toolkit** tool window opens at the bottom (the lineage graph is shown there).

### 8.2 Connecting to an engine (configure once)

Both editions work the same way internally but differ in where you enter commands: **VS Code uses the command palette + the right-hand side of the status bar**, **JetBrains uses the Tools menu + a status bar widget**. Jump straight to the subsection for the IDE you use.

Two connection modes — default is "auto": if a platform URL is configured it uses **remote** mode, otherwise **local** mode.

| Mode | When to use | What you need |
|------|-------------|---------------|
| **Local** | DataZhagu desktop (Personal Premium or above) is installed on this machine | The engine program location (or let the plugin find it) |
| **Remote** | A DataZhagu platform is deployed on your intranet | Platform URL + the personal API token assigned by your admin |

#### 8.2.1 VS Code edition

Where everything lives:

| Action | Where to find it |
|--------|------------------|
| Open all DataZhagu commands | `Ctrl+Shift+P` → type `DataZhagu` |
| See connection state / open settings with a click | The "DataZhagu: …" indicator at the right of the status bar |
| See the dialect in use / switch dialect | The "Dialect: …" indicator at the right of the status bar |

**Local mode**

> Local mode needs **no API token**. The plugin automatically fetches an `X-Access-Token` from the local engine it spawns (process-level, no manual step).

1. Press `Ctrl+Shift+P` to open the command palette, type `DataZhagu`, and choose **Select Engine Program**.
2. In the dialog, select the DataZhagu **installation folder** (for example `C:\Users\<your-name>\AppData\Local\Programs\Shumai\DataZhagu`), or select `esther-server.exe` directly, then confirm.
   - You can skip this step: the plugin looks for the engine in common installation locations (including the Windows registry). Only when the status bar says "DataZhagu engine not found" do you need to point it out manually.
3. The next time you run any analysis command, the plugin starts a background engine instance and connects automatically — with an isolated data directory (default `%LOCALAPPDATA%\Shumai\EstherIdeEngine`) that does not interfere with the desktop app.
4. When you are done, run **Stop Background Engine** to shut that instance down.

![VS Code command palette: type DataZhagu to list all plugin commands, Select Engine Program highlighted](assets/08-engine-path.png)

**Remote mode**

1. First set the platform URL: click the "DataZhagu: …" indicator at the right of the status bar → **Connection Settings** → **Open Settings**, then add this line to the `settings.json` that opens:
   ```json
   "shumai.engine.url": "http://data-gov.internal:8000"
   ```
   (If you prefer the GUI, search `shumai.engine.url` in the VS Code Settings and fill it in there.)

   ![VS Code Settings: DataZhagu Toolkit configuration, Engine Url field with the platform address](assets/08-remote-settings.png)
2. On the platform Web UI, open the **MCP Token** page (`http://<platform-url>/mcp-tokens`) and create a personal API token (it starts with `estm_`). Click **+ New Token** at the top right, type a name (e.g. "VS Code plugin") and set the expiry, then confirm.

   ![Platform Web UI: MCP Token page with the New Token dialog open (English UI)](assets/08-platform-mcp-token.png)
3. Back in VS Code, `Ctrl+Shift+P` → **Set Platform API Token**, paste the token and press Enter (the token is stored only in the local credential store).
4. To replace or clear it, run the command again: pasting a new token overwrites the old one, pressing Enter on an empty input clears it.

   VS Code shows this as an inline password prompt (JetBrains opens a modal dialog — see the JetBrains section 8.2.2 below for that screenshot):

   ![Set Platform API Token: paste the personal API token starting with estm_, press Enter on empty to clear](assets/08-set-token.png)

#### 8.2.2 JetBrains edition (IntelliJ IDEA / PyCharm etc.)

Where everything lives:

| Action | Where to find it |
|--------|------------------|
| Open all DataZhagu commands | Menu bar `Tools → DataZhagu Toolkit` |
| See connection state | The DataZhagu connection widget at the bottom-right of the status bar |
| Change connection mode, engine path, token, dialect and every other setting | `Settings` → search for **DataZhagu Toolkit** → open the configuration page |

**Local mode**

> Local mode needs **no API token**. The plugin automatically fetches an `X-Access-Token` from the local engine it spawns (process-level, no manual step).

1. Open `Settings`, search for **DataZhagu Toolkit**, and open the plugin configuration page.
2. Set "Connection mode" to **Local**.
3. Next to "Engine program path", click **Browse…**, then select the DataZhagu **installation folder** (for example `C:\Users\<your-name>\AppData\Local\Programs\Shumai\DataZhagu`), or select `esther-server.exe` directly, then confirm.
   - You can leave this empty: the plugin looks for the engine in common installation locations (including the Windows registry). Only when the connection widget says "DataZhagu engine not found" do you need to point it out manually.
4. Apply and OK. The next time you run any analysis command (`Tools → DataZhagu Toolkit → Analyze …`), the plugin starts a background engine instance and connects automatically — with an isolated data directory (default `%LOCALAPPDATA%\Shumai\EstherIdeEngine`) that does not interfere with the desktop app.
5. When you are done, run `Tools → DataZhagu Toolkit → Stop Background Engine` to shut that instance down.

![JetBrains Settings → DataZhagu Toolkit configuration page: DataZhagu Toolkit selected in the left sidebar, Connection mode set to local, all configurable items visible on the right (engine path, data dir, startup timeout, platform URL, dialect, file limit, include/exclude globs etc.)](assets/08-jb-engine-path.png)

**Remote mode**

1. Open `Settings → DataZhagu Toolkit`, set "Connection mode" to **Remote**.
2. Fill in "Platform URL" with your company's DataZhagu platform address, for example `http://data-gov.internal:8000`.
3. On the platform Web UI, open the **MCP Token** page (`http://<platform-url>/mcp-tokens`) and create a personal API token (it starts with `estm_`).
4. Back in the IDE, open `Tools → DataZhagu Toolkit → Set Platform Token`. A modal dialog appears — paste the token and click **OK** to save (the token is stored only in the local credential store).

   ![JetBrains Set Platform Token modal dialog: paste the token starting with estm_, OK saves / Cancel aborts](assets/08-jb-set-token.png)

5. To replace or clear it, run the command again: pasting a new token overwrites the old one; leaving the input empty and clicking **OK** clears it.

#### 8.2.3 Connection state reference

| Status bar text (VS Code) | Meaning | What to do |
|---------------------------|---------|------------|
| DataZhagu: Not connected | The engine has never been connected | Run an analysis, or click the indicator → Reconnect engine |
| DataZhagu: Starting engine… | The local engine is being launched | Wait a few seconds |
| DataZhagu: Connected (local) | The local engine is ready | Start analyzing |
| DataZhagu: Connected (enterprise) | Connected to the company platform | Start analyzing |
| DataZhagu: Unauthorized | Your edition does not include the IDE plugin, or no license is imported | Follow the dialog to upgrade / import a license |
| DataZhagu: Engine upgrade required | The installed package is Personal Base (no plugin endpoint) | Upgrade to Personal Premium or above and reinstall the engine |
| DataZhagu: Engine stopped | The background engine process has exited | Run an analysis again to restart it |

> The JetBrains widget shows the same states with slightly different wording.

#### 8.2.4 Common settings

| Setting | Default | Description |
|---------|---------|-------------|
| `shumai.engine.mode` | `auto` | Connection mode: auto / local / remote |
| `shumai.engine.executablePath` | empty | Engine program path for local mode; auto-detected when empty (using the "Select Engine Program" command is recommended) |
| `shumai.engine.dataDir` | empty | Data directory for the engine instance managed by the plugin; defaults to `%LOCALAPPDATA%\Shumai\EstherIdeEngine` |
| `shumai.engine.startupTimeoutSec` | `30` | Seconds to wait for the local engine to become ready (5–300) |
| `shumai.engine.url` | empty | Platform URL for remote mode |
| `shumai.analyze.defaultDialect` | `auto` | Default analysis dialect; `auto` lets the engine detect it — fix a dialect when you know the source system |
| `shumai.analyze.includeGlobs` | common SQL / ETL extensions | Include patterns for folder analysis |
| `shumai.analyze.excludeGlobs` | `target`, `node_modules`, `.git` | Exclude patterns for folder analysis |
| `shumai.analyze.maxFiles` | `200` | Maximum number of files per folder analysis (1–500) |
| `shumai.language` | `auto` | UI language (auto / Chinese / English) |
| `shumai.links.pricing` | empty | Pricing page opened by upgrade-guidance buttons; when empty the buttons are hidden |

> **Settings in the JetBrains edition**: open `Settings` and search for **DataZhagu Toolkit**. The settings correspond one-to-one with the table above (UI language, connection mode, engine path, data directory, startup timeout, platform URL, analysis dialect, file limit, include / exclude patterns, pricing link).

### 8.3 Three ways to analyze

#### 8.3.1 Analyze selected SQL

Useful for a quick check of a SQL snippet.

1. Select the SQL fragment to analyze in the editor (joins, subqueries, CREATE statements and so on are all supported).
2. Right-click and choose **Analyze Selected SQL**; or:
   - VS Code: `Ctrl+Shift+P` → **Analyze Selected SQL**;
   - JetBrains: `Tools → DataZhagu Toolkit → Analyze SQL Selection`.
3. A lineage graph panel opens **beside** the editor (in the bottom tool window on JetBrains), titled with the current file name.

   The JetBrains editor context menu is shown in 8.3.2; VS Code's equivalent entry sits lower in its menu.

#### 8.3.2 Analyze a whole file

Supported file types:

| File type | Extensions |
|-----------|------------|
| SQL scripts | `.sql` |
| Kettle (Pentaho) | `.ktr` (transformation), `.kjb` (job) |
| SSIS | `.dtsx`, `.xml` |
| DataX | `.json` |

Three ways to start (context menus work on both IDEs; the text differs slightly):

1. In the editor, right-click → **Analyze File Lineage** (JetBrains shows **Analyze This File**);
2. In the Explorer / Project view, right-click the file → same command;
3. VS Code: `Ctrl+Shift+P` → **Analyze File Lineage** (analyzes the currently open file); JetBrains: `Tools → DataZhagu Toolkit → Analyze This File`.

   The JetBrains editor context menu looks like this (VS Code's equivalent entry sits lower in its menu):

   ![JetBrains editor context menu: DataZhagu: Analyze This File highlighted](assets/08-jb-context-menu.png)

> Any other extension triggers "Unsupported file type" — check that the file type is listed in the table above.

#### 8.3.3 Analyze a folder (batch merge)

Useful when you want to see, in one graph, the merged lineage of all SQL and ETL jobs in a project or directory.

1. In the Explorer / Project view, right-click the target folder:
   - VS Code shows **Analyze Folder Lineage**;
   - JetBrains shows **Analyze Folder (Merge)**.

   The JetBrains folder context menu looks like this:

   ![JetBrains folder context menu: DataZhagu: Analyze Folder (Merge) highlighted](assets/08-jb-folder-menu.png)
2. The plugin collects files by rule: by default it includes `.sql`, `.ktr`, `.kjb`, `.dtsx` and `.json`, and excludes the `target`, `node_modules` and `.git` directories. Folder analysis does **not** include `.xml` by default (single-file analysis does support it); if your project uses SSIS `.xml` packages, add `**/*.xml` to the include patterns.
3. A progress notification appears (upload first, then parse file by file) and can be cancelled at any time.
4. When it finishes, the graph is titled "Folder merge · N files"; the **Output** panel lists the result per file (success / failure) together with node, edge and warning counts.

Notes:

- A single run analyzes at most `200` files (`shumai.analyze.maxFiles`, adjustable up to 500). If you exceed it, pick a smaller subfolder or raise the limit.
- If the folder has more than 150 files or totals more than 10 MB, a confirmation dialog appears before the run starts, to avoid long waits.
- It is best to fix the dialect to the actual source database: `auto` guesses from keywords, and large mixed-dialect folders are prone to misdetection.

> **Switching dialects**: click the dialect indicator in the status bar (VS Code), or run **Set Analysis Dialect** in JetBrains, and pick from the list — it contains `auto` plus 29 database dialects, with licensed ones marked "licensed".

### 8.4 Reading the lineage graph

The lineage graph opens in VS Code's side panel (JetBrains uses the bottom tool window — same look, different position). Running another analysis in the same window reuses the panel. From left to right on the top bar: dialect badge, current filename, search box, table/column-level toggle, Customize, Reset, and Export buttons. In the middle are node cards grouped by table, with directed edges showing lineage direction between tables.

![VS Code lineage graph panel: top bar has dialect badge oracle + filename + search + table/column toggle + Customize/Reset/Export; middle shows dept table → dept_json_v view (labeled "View" in green)](assets/08-graph-overview.png)

**Toolbar**

- **Dialect badge**: the dialect detected or specified for this analysis;
- **Title**: the analyzed file name, or "Folder merge · N files";
- **Warning count** (`⚠ N`): click to expand the parse warnings, including the warning code, description and the related SQL fragment;
- **Export**: export the current lineage as CSV (see [8.5](#85-exporting-lineage-csv)).

**Common graph operations**

| Action | Effect |
|--------|--------|
| Click a column | Highlight that column's upstream and downstream paths and dim the rest |
| Hover the `ƒ` badge on an edge | Show the transform expression for that column (for example `price * qty`) |
| Search (`Ctrl+F`) | Find nodes by table / column name, with previous / next match |
| Filter panel | "Simplify lineage" switches between **table level** and **column level**, and lets you choose node types, edge types and whether to show isolated nodes |
| Reset | Return to the initial view (restores column-level simplification and clears selection and queries) |
| Full screen | Expand the graph to fill the window for an overall view |
| Select a node or column, then choose a direction | Query its **upstream**, **downstream** or **both** lineage |
| The `+` next to a node | Expand more lineage upstream / downstream, layer by layer |

### 8.5 Exporting lineage CSV

1. Click **Export** in the graph toolbar; or run:
   - VS Code: `Ctrl+Shift+P` → **Export Lineage CSV**;
   - JetBrains: `Tools → DataZhagu Toolkit → Export Lineage CSV`.
2. Choose where to save the file; a notification confirms "Lineage CSV saved to: <path>".

Each CSV row is one lineage edge, with a fixed set of columns:

| Column | Meaning |
|--------|---------|
| `source_fqn` | Fully qualified name of the upstream object (schema.table) |
| `source_column` | Upstream column name |
| `target_fqn` | Fully qualified name of the downstream object |
| `target_column` | Downstream column name |
| `edge_type` | Lineage type: `DIRECT`, `TRANSFORM`, etc. |
| `transform_expr` | Transform expression (empty for direct mappings) |

### 8.6 Command reference

In VS Code, type `DataZhagu` in the command palette (`Ctrl+Shift+P`) to see all commands; in JetBrains they live under `Tools → DataZhagu Toolkit` (menu items are in English, e.g. `Analyze SQL Selection`, `Analyze This File`, `Analyze Folder (Merge)`).

| Command | Purpose | Shortcut entry |
|---------|---------|----------------|
| **Analyze Selected SQL** | Analyze the selected SQL fragment | Editor context menu / command palette |
| **Analyze File Lineage** | Analyze the current file (`.sql` or ETL) | Editor context menu / Explorer context menu / command palette |
| **Analyze Folder Lineage** | Batch-analyze a folder and merge the lineage | Explorer folder context menu |
| **Show Lineage Graph** | Open or switch to the lineage graph panel | Command palette |
| **Export Lineage CSV** | Export the current lineage as a CSV edge list | Graph toolbar "Export" / command palette |
| **Connection Settings** | Reconnect, select the engine, open settings, stop the engine | Click the status bar indicator |
| **Diagnose Engine Connection** | Show troubleshooting hints when a connection fails | Command palette / error dialog |
| **Stop Background Engine** | Stop the engine started by the plugin in local mode | Command palette / Connection Settings |
| **Set Analysis Dialect** | Change the default analysis dialect | Status bar dialect indicator / command palette |
| **Select Engine Program** | Point to `esther-server.exe` or its installation folder | Command palette / error dialog |
| **Set Platform API Token** | Store the `estm_` token for remote mode | Command palette / 401 dialog |

> **JetBrains edition differences**: core lineage features match the VS Code edition. When connected to an enterprise platform whose engine includes the data quality module, an extra **Data Quality** tab appears in the bottom tool window (overall score, pass / warn / fail distribution, recent check details, with a refresh button at the top right). Personal-edition engines do not include that module, so the tab does not appear.

### 8.7 Licensing and troubleshooting

| Message | Cause | What to do |
|---------|-------|------------|
| "The installed DataZhagu edition (Personal Base) does not include the IDE plugin" | The installed package is Personal Base | Upgrade to Personal Premium or above and reinstall the engine |
| Entitlement / upgrade guidance | Your edition does not include the IDE plugin, or the dialect is not licensed | Follow the dialog and click "Upgrade options"; for dialects, switch to a licensed one |
| The engine exits on startup because it is not licensed | No valid license is imported on this machine | Click "Open activation page" in the dialog, import a license and retry |
| "DataZhagu engine not found" | Desktop edition not installed, or installed in an uncommon location | Install DataZhagu desktop; VS Code: `Ctrl+Shift+P → Select Engine Program`; JetBrains: set it in `Settings → DataZhagu Toolkit` |
| Engine startup timed out | Slow startup or blocked by security software | First check that the desktop app opens normally, then raise "Startup timeout" in settings |
| API token no longer valid (401) | The token was revoked or is not configured | Recreate it on the platform's "MCP Token" page, then run "Set Platform API Token" |
| "This engine requires API authentication" | The enterprise platform requires a token on every request and none is configured yet | Click "Set platform token" in the dialog, or "Open MCP Token page" to create one |
| Cannot connect to the engine / analysis failed | Wrong platform URL or engine path | Click "Diagnose connection" in the dialog, or run "Select Engine Program" again |
| The selected folder exceeds the file limit | The folder is too large | Pick a smaller subfolder, or raise "Maximum files per analysis" |
| "Unsupported file type" | The extension is not in the supported list | Only `.sql` and `.ktr` / `.kjb` / `.dtsx` / `.xml` / `.json` are supported |

---
