# 2. Installation & Licensing


DataZhagu ships in three SKUs: **Personal edition** (Windows single-machine package), **Business edition** (server deployment) and **OEM edition** (SDK-based custom distribution). The license flow is the same for all three: register → claim a trial coupon → submit the machine fingerprint in the console → download the license file `esther.lic`.

### 2.1 Personal edition: Windows single-machine package

- Register and sign in to the console on our website [shumai-data.com](https://shumai-data.com), claim the universal trial coupon (works with every edition; trial duration is shown on the coupon), then download the Windows single-machine package;
- The package has an **embedded browser UI and works out of the box**: it opens the local page automatically after startup — no web deployment needed;
- The API is accessible from the local machine only, fitting single-machine analysis on a personal computer;
- Runtime data is created automatically under `data/` in the program directory (SQLite + Kuzu graph database) — no external database required. On first startup an administrator account **admin** (initial password **admin123**) is created automatically — keep it safe after signing in;
- **Changing the port**: set the `ESTHER_PORT` environment variable and restart.

### 2.2 Business edition: server deployment

1. Prepare a server with Python ≥ 3.10;
2. Install the server-side Python package `esther` (includes the REST API service components);
3. Start the service: `python -m uvicorn esther.server.api.main:app --port 8000` (default port `8000`; adjust via the `ESTHER_PORT` environment variable or the `[server] port` config key — see [Chapter 11](11-configuration.md));
4. Open `http://<server-ip>:8000` in your browser and sign in;
5. Integration: use the `esther-cli` command line for scripted batch analysis (see [Chapter 10](10-cli.md)) and the REST API for system integration (see [Chapter 9](09-rest-api.md)).

### 2.3 OEM edition: SDK-based custom distribution

The OEM edition is distributed as a customizable SDK. Installation and deployment follow the [Business edition](#22-business-edition-server-deployment) flow; deliverables and integration details are provided through our business contact.

### 2.4 Licensing

- **A valid license is required to start**: request a license file (`esther.lic`) before deployment; without one the server will not start.
- **Claim a trial license**: new users receive a universal trial coupon upon registration (works with every edition; trial duration is shown on the coupon):
  1. Register an account on [shumai-data.com](https://shumai-data.com) and sign in to the console — the trial coupon is claimed automatically;
  2. Run `esther-cli license fingerprint` to get the machine fingerprint (64 hex characters), submit it and download the license file `esther.lic` from **License Management** in the console;
  3. Place `esther.lic` in the program directory; alternatively call the REST endpoint `POST /api/license/activate` to import the `esther.lic` text directly — once verified it **takes effect hot** (no restart needed; see [9.4](09-rest-api.md#94-license-endpoints-no-login-token-required-before-activation)).
- **Checking status**: `esther-cli license status` (mode / features / tier / dialect·ETL·ORM whitelists / expiry / fingerprint), or the `GET /api/license` endpoint.
- **Expiry & migration**: once a license expires the server stops starting and resumes right after renewal; licenses are bound to the machine fingerprint — to migrate to another server, contact the admin to re-bind (console ticket or support@shumai-data.com).

> Starting without a license exits immediately with instructions to obtain a machine fingerprint and request a license — this is expected; complete the request flow above first.

### 2.5 Security notes

- The program is a Nuitka native build; some antivirus products may false-positive on it — add it to the allowlist. Dependencies are statically linked; no VC++ runtime installation is required.
- `POST /api/analyze` currently has no authentication — deploy on an **internal network**. The `/api/v1/*` endpoints require a login token.

---
