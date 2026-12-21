# 12. FAQ & Known Limitations


**Q: Auto-detection picked the wrong dialect.**
A: Mixed-dialect scripts can be misdetected — specify the dialect manually. Confirm available dialects via `GET /api/dialects`.

**Q: Can dynamic SQL (`EXECUTE IMMEDIATE` / `sp_executesql`) be analyzed?**
A: SQL assembled at runtime cannot be expanded statically. DataZhagu detects it, emits a `DYNAMIC_SQL` warning and marks affected nodes at 30% confidence — nothing is silently dropped.

**Q: Are analysis-page results saved?**
A: Analysis-page results are kept in the current user's temporary sandbox — each user keeps only their latest analysis, and a new analysis overwrites the previous one. They do not enter the asset catalog or project statistics. Use extraction pipelines for long-lived, cross-object lineage (Chapter 5).

**Q: Why must a SQL package in an extraction pipeline declare a dialect?**
A: Auto-detection over a whole package is prone to misjudgment, which would silently drop parses and assets. Script packages therefore require an explicit database type, double-checked at run time.

**Known limitations**

| Limitation | Details |
|------------|---------|
| Traversal depth | No hard cap (runs to full depth by default); for very large graphs, narrow the view with type filters / endpoint tracing |
| Auto-layout layers | At most 12 layers per graph; for very large graphs, browse per asset |
| GOTO static uncertainty | DML skipped by GOTO is flagged with `GOTO_UNCERTAINTY` and conservatively marked |
| Antivirus false positives | Nuitka builds may trigger some antiviruses — allowlist the program |

---

## Purchasing & Licensing FAQ

The most common questions from our website visitors. For anything else, visit [shumai-data.com](https://shumai-data.com) and contact us.

**Q: How do I get a trial license?**

Every registration on our website [shumai-data.com](https://shumai-data.com) comes with a **30-day full-feature universal trial coupon** (works with every tier). Redeem it at checkout — the license is issued automatically and can be downloaded from the console.

**Q: How long does a bank-transfer order take to take effect?**

Our finance team verifies payment within 1 business day of receipt; the order then becomes active and the license is generated automatically.

**Q: Can I get an invoice?**

Electronic VAT general invoices only (e-invoices). You can request an invoice from the console after payment; business entities must complete business certification first.

**Q: What if I change computers?**

In the old machine's DataZhagu app, open **Settings → Unbind this machine** to generate an unbind credential (valid for 10 minutes). Then sign in to the console, open **Licenses** → click **Unbind for New Machine** on the license card → paste the credential (or load it from the exported file) and submit. Once the slot is released, download the bundle again on the new machine and import it. Self-service migration is limited to 3 times per year with at least 30 days between two, and re-binding is free; the old machine's license becomes invalid immediately.

**Q: Will I lose data when my license expires?**

No. Expiration only disables paid features; local data is fully preserved and restored immediately upon renewal.

**Q: Why do some API endpoints return 404?**

On Personal / Personal Plus engines, modules not included in the tier are physically trimmed at build time — their routes simply do not exist (404, not 403). See [9.6](09-rest-api.md#96-tier-gated-endpoints) for the tier-gated endpoint list.

**Q: Which deployment options are supported?**

Three delivery forms — Windows / Linux / Docker — all running fully offline; data never leaves your intranet.
