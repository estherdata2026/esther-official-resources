# 3. Quick Start: Your First Lineage Analysis

Using Personal / Personal Plus as the example (install and activate first — see [Chapter 2](02-install-licensing.md)):

1. Start DataZhagu from the **desktop shortcut** or the **Start menu**. The interface opens automatically — **no sign-in needed** — and lands on the home page.

   > **Business edition**: open `http://<server-ip>:8000` in your browser and sign in with the administrator account (initial account **admin** / **admin123** — change the password right after the first sign-in). After signing in you land on the home page; the remaining steps are the same as Personal.

2. Click **SQL Lineage** in the left navigation to open the SQL lineage analysis page. On first load the page **automatically runs a demo SQL** and renders the lineage graph — you see results immediately.

![First load of the lineage page with auto demo](assets/03-analyze-first-load.png)

3. Paste your own SQL into the editor (multiple statements, stored procedures and CREATE statements are all fine).
4. Pick the dialect from the dropdown.
5. Click **Analyze**.

6. Inspect the results:
   - Stats bar: **node / edge / warning counts** and the detected dialect
   - **Lineage graph** tab: the interactive graph; the toolbar supports direction / depth / type filters / endpoint tracing (see [4.6](#46-graph-interactions--lineage-queries))
   - **Table** tab: a spreadsheet-style lineage data table with filtering, sorting, pagination and CSV export
   - **JSON** tab: the raw result, identical to the API response
   - Warnings panel: click a warning to locate it in the SQL

> Note: analysis-page results are kept in the current user's temporary sandbox (each user keeps only their latest analysis; results do not enter the asset catalog or project statistics). For persistent lineage that supports cross-object tracing, use metadata extraction pipelines (see Chapter 5).

---
