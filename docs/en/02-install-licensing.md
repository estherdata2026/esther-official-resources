# 2. Installation & Licensing

DataZhagu ships in four SKUs: **Personal edition** (Windows installer), **Personal Plus edition** (same Windows installer, plus the IDE plugins), **Business edition** (server deployment) and **OEM** (SDK-based custom distribution).

| Tier | Price | Key differences |
|------|-------|-----------------|
| **Personal** | ¥35/mo · ¥90/quarter · ¥299/yr | 1 SQL dialect (of your choice) + 1 ETL adapter; Windows installer; no CLI / API / SDK / team collaboration |
| **Personal Plus** | ¥59/mo · ¥159/quarter · ¥599/yr | 3 SQL dialects (of your choice) + 1 ETL adapter; **same Windows installer** as Personal, plus the **IDE plugins** (VS Code / JetBrains); early access to new dialects |
| **Business** | quote on request | All modules (incl. advanced data governance); intranet multi-seat, unlimited users; CLI + intranet API; Windows / Linux / Docker; ticket & email support (1–2 business days) |
| **OEM** | offline contract | White-label SDK embedding, 8+ dialects of your choice; perpetual license + annual upgrade service fee |

> Personal and Personal Plus are fixed-price self-service purchases with fixed quotas (no add-ons); dialects can be swapped 1:1 for free (3 swaps per year, 30 days between swaps). Latest pricing: the pricing page on [shumai-data.com](https://shumai-data.com).

**Overall flow** (Personal / Personal Plus, about 10 minutes):

```text
Register → claim a trial coupon → place a ¥0 trial order → download & start the app
        → copy the machine fingerprint → download the license bundle in the console
        → import the bundle → start using the product
```

### 2.1 Step 1: Register and claim the trial license (all tiers)

1. Open [shumai-data.com](https://shumai-data.com) and click **Sign Up Free** in the top-right corner. Enter your email, set a password, type the **6-digit verification code** sent to your mailbox, then click **Sign Up** (optionally expand "Add company info" to register as a business user). After signing up, the sign-in dialog opens automatically — sign in with the email and password you just set.

![Sign-up dialog on the website](assets/02-register.png)

2. In the **console**, open **My Coupons** in the left navigation: active trial-coupon campaigns are listed at the top — click **Claim Now**, and the coupon appears in your coupon wallet below.

![Claiming a trial coupon in My Coupons](assets/02-coupons-claim.png)
3. Back on **My Coupons**, find the claimed trial coupon in your wallet and click **Redeem at Checkout**. The checkout page is a four-step wizard: **Confirm Order → Accept Agreement → Upload Receipt → Done**. The **Upload Receipt** step only appears when **Corporate Transfer (requires company verification)** is selected; **Alipay** payments and **¥0 trial-coupon** orders need no receipt and skip that step automatically. On the **Confirm Order** step, verify the following:

   - **Edition**: switch between **Personal** and **Personal Plus** (Enterprise is now quote-based and cannot be ordered on this page — use **Pricing Quote** to contact sales for a custom plan);
   - **Licensed dialects** / **ETL adapters**: how many you can pick depends on the edition, not on whether you use a trial coupon — Personal allows 1 dialect + 1 ETL adapter, Personal Plus allows 3 dialects + 1 ETL adapter;
   - **License term**: fixed at **30 days (fixed by the trial coupon)** and not editable;
   - **Payment method**: keep the default **Alipay** (Corporate Transfer is also available but requires company verification);
   - **Coupon**: make sure **30-day trial coupon (¥0 trial of the selected edition)** is selected;
   - Check the summary (*Personal · 30-day trial*, coupon discount **-¥0 (full amount)**, license validity **30 days**), confirm the **amount due is ¥0**, then click **Next**.

![Placing a ¥0 trial order at checkout](assets/02-checkout-trial.png)

4. **Accept the agreement**: the page warns *please read the key terms below; the full agreement follows — you must tick the box before the order can be submitted*. Read the key terms (trial scope / license term / refund policy / prohibited conduct / trial and billing), optionally expand the full **Software License and Service Agreement v2026.12**, tick **I have read and agree to the Software License and Service Agreement** (the confirmation record is bound to the order), then click **Agree and Submit Order (¥0)**.

![Accepting the agreement and submitting the order](assets/02-trial-agreement.png)

5. Once submitted, the ¥0 order **is paid and the trial license is issued automatically**. The Done page shows **"Trial License Issued"** and prompts you to submit the machine fingerprint in License Management to download `esther.lic` (30-day trial, 1 machine); click **Go to License Management** to continue with the download and import steps in [2.3](#23-step-3-activate-the-license).

![Trial license issued](assets/02-trial-issued.png)

> The trial is **full-feature**: everything in the selected edition is available during the trial, and it does **not change product scope** (dialect and ETL quotas follow the selected edition and match a paid license); it expires automatically with no auto-charge and no conversion to a paid order, and your local data remains exportable.

### 2.2 Step 2: Download and start (Personal / Personal Plus, Windows installer)

1. In the console, open **Downloads** in the left navigation and download the Windows installer **for your tier**: `DataZhagu-setup-personal-<version>.exe` for Personal, `DataZhagu-setup-personal_plus-<version>.exe` for Personal Plus (same shape, different tier label — the Start menu entry and shortcuts also carry the tier name).

![Downloads page in the console](assets/02-downloads-page.png)

2. Double-click the installer and follow the setup wizard (it installs to your user directory by default — **no administrator rights required**; you can change the directory in the wizard); tick **Launch DataZhagu** at the end to start right away, or open it later from the **desktop shortcut** or **Start menu** — the interface opens automatically;
3. **No sign-in is needed**: Personal and Personal Plus are single-machine, single-user editions and go straight to the workspace. The first launch shows an **End User License Agreement** dialog — click **Accept** to continue; if the copy is not yet licensed, a **Activation required** guide appears (① copy the machine fingerprint ② download the bundle in the web console ③ import the bundle) — follow [2.3](#23-step-3-activate-the-license).

![App interface after first start](assets/02-desktop-first-start.png)

### 2.3 Step 3: Activate the license

1. **Copy the machine fingerprint**:
   - If the **Activation required** guide appears on launch, copy the fingerprint from step ① right in that guide;
   - Otherwise click the **owner name in the top-right corner** (the lock-icon chip showing your name / company) to open the **License Management** page; the status card shows the **Machine fingerprint** (64 hex characters) — click **⧉ Copy** next to it.
   Business / server builds can also use the CLI (Personal and Personal Plus do not ship a CLI): `esther-cli license fingerprint`.

![License Management page: copy the machine fingerprint](assets/02-license-fingerprint.png)

2. **Download the license bundle**: sign in at [shumai-data.com](https://shumai-data.com) and open the **console**, click **Licenses** in the left navigation, then click **Download Bundle (lic + dialect packs)** on the license card. Paste the fingerprint into the **Machine Fingerprint** field in the dialog and confirm — a `.epkg_bundle` file downloads (it only works on that machine).

![Downloading the license bundle in License Management](assets/02-license-download1.png)
![Downloading the license bundle in License Management](assets/02-license-download2.png)
3. **Import the license**: in the app's **License Management** page, find the **Import / renew authorization bundle** area and select the downloaded `.epkg_bundle` — it **takes effect immediately, no restart needed**.

![Three-step bundle import guide](assets/02-activate-import.png)

4. **Confirm activation**: back at the top of the **License Management** page, the status should read **Licensed** (**Trial** during the trial period), and the **granted capabilities** list (SQL dialects, ETL tools, ORM frameworks) is visible. Then continue with [Chapter 3](03-quick-start.md) for your first lineage analysis.



> Starting without a valid license shows a prompt to obtain the machine fingerprint and activate — this is expected; follow this section.

### 2.4 Business edition: server deployment

1. Prepare a server with Python ≥ 3.10;
2. Install the server-side Python package `esther` (includes the REST API service components);
3. Start the service: `python -m uvicorn esther.server.api.main:app --port 8000` (default port `8000`; adjust via the `ESTHER_PORT` environment variable or the `[server] port` config key — see [Chapter 11](11-configuration.md));
4. Open `http://<server-ip>:8000` in your browser and sign in with the initial administrator account: user **admin**, initial password **admin123** (change the password right after signing in and keep it safe);
5. Licensing: Business licenses follow the same [2.1](#21-step-1-register-and-claim-the-trial-license-all-tiers) / [2.3](#23-step-3-activate-the-license) flow in the web console — run `esther-cli license fingerprint` on the server, submit it under License Management, download the bundle and place `esther.lic` in the program directory, then restart the service; alternatively call `POST /api/license/activate` to import the license text directly — it takes effect hot (see [9.4](09-rest-api.md#94-license-endpoints-no-login-token-required-before-activation));
6. Integration: use the `esther-cli` command line for scripted batch analysis (see [Chapter 10](10-cli.md)) and the REST API for system integration (see [Chapter 9](09-rest-api.md)).

### 2.5 OEM: SDK-based custom distribution

OEM is distributed as a customizable SDK (wheels: `esther_catalog` / `esther_lineage` / `esther_ingestion`). Installation and deployment follow the [Business edition](#24-business-edition-server-deployment) flow; deliverables and integration details are provided through our business contact.

### 2.6 Day-to-day license operations

**Checking status**

- In the app: click the **owner name** (lock icon) in the top-right corner to open the **License Management** page (status / tier / expiry / days left / granted capabilities / license owner & serial number);
- Command line (business / server builds only): `esther-cli license status`;
- API (business / server builds only): `GET /api/license` (see [9.4](09-rest-api.md#94-license-endpoints-no-login-token-required-before-activation)).

**Expiry & renewal**

- Once a license expires the app stops starting; local data is fully preserved and restored right after renewal;
- Renewal time **extends from the expiry date** (no remaining days are wasted); the console shows a renewal banner 30 days before expiry — click **Renew Now** on it.

**Migrating to another machine**

Licenses are bound to the machine fingerprint — one license, one machine. Migration flow (limited to 3 per year, 30 days between two):

1. On the **old machine**, open **Settings → Unbind this machine** in the DataZhagu app and export the **unbind credential** (text or file, valid for 10 minutes); the old machine's license becomes invalid immediately (business / server builds can also run `esther-cli license unbind`);
2. In the web console, open **License Management** → click **Unbind for New Machine** on the license card → paste the credential into the field (or use **Load from file**) — once submitted, the binding slot is released immediately;
3. On the **new machine**, repeat [2.3](#23-step-3-activate-the-license): copy the fingerprint, download the bundle again and import it.

**Changing dialects**

To adjust the selected SQL dialects after purchase: click **Change Dialects** on the license card in License Management and re-select (same count as the original — an equal swap). It is free and effective immediately; limited to 3 swaps per year with a 30-day interval; after the swap, **re-download the bundle** and import it (the old bundle becomes invalid).

### 2.7 Security notes

- The program is a native build; some antivirus products may false-positive on it — add it to the allowlist.

---
