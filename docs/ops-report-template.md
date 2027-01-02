# Shared Daily Ops Report Template

Single source of truth for the consistent **6-band HTML layout** used across:
- `zachariahpyoung/tip-calc-slider` (`android-ops-daily-report`)
- `zachariahpyoung/firm_website` (`firm-ops-daily-report`)
- `zachariahpyoung/shootkeeper` (`shootkeeper-ops-daily-report`)

> Changes under `docs/**` are ignored by CI (`paths-ignore`) and do not trigger builds or deploys.

## Output & Hub Rules
- Overwrite the single latest report file on every run:
  `C:\tools\reports\scheduled\<agent-id>\index.html`
- Include a self-contained HTML document (no external CDN dependencies, adaptive light/dark theme via `<meta name="color-scheme" content="light dark">` + CSS `light-dark()` + `@media (prefers-color-scheme: dark)` fallback).
- Top bar must include a back link: `<a class="back-link" href="../../index.html">&larr; Master Reports Hub</a>`.
- Update the matching `<article class="agent-card" data-agent-id="<agent-id>">` inside `#scheduled-grid` in `C:\tools\reports\index.html`:
  - Update the `<h3><a href="./scheduled/<agent-id>/index.html">...</a></h3>` link.
  - Update the status pill (`OK` → `status-ok`, `WARN` → `status-warn`, `ALERT` / `FAIL` → `status-critical`).

## Canonical 6-Band Layout (Top → Bottom)

1. **Band 1 — Hero Summary & Action Required**
   - Title + single rolled-up status pill (`OK` / `WARN` / `ALERT` / `FAIL`).
   - 2–3 concise highlight bullets covering what changed and what needs attention.
   - **Action Required** callout box directly underneath (or a slim green "All clear" strip when 0 items require action).

2. **Band 2 — KPI Strip (5–6 Uniform Cards)**
   - Consistent card grid: `Health` · `Alerts / Logs` · `Traffic / Store` · `Cost / AR` · `Batch Jobs` · `GitHub`.

3. **Band 3 — Live App & Platform Health**
   - **Web repos (`firm_website`, `shootkeeper`):** HTTP routes & latency, TLS expiry, security headers, unauthenticated `POST /api/mcp` (`401`), and Cloud Run 24h logs.
   - **Android repo (`tip-calc-slider`):** D&B / D-U-N-S Case status, Google Play Console notices, and release/signing readiness.

4. **Band 4 — Data, Traffic & Spend (2-Column Project-Specific Slot)**
   - Only band tailored to each project (Firestore/QBO, GA4, GSC, BigQuery billing/tables, Artifact Registry meter, or Gmail highlights).

5. **Band 5 — Batch Jobs (`.batch-jobs-section`, Identical Shared Card)**
   - Always positioned **right above GitHub Status**.
   - Header: `Batch Jobs (<gcp-project-id>)` + rolled-up pill (`3/3 OK`, `FAIL (0/1 OK)`, or omit/`N/A` if the repo has no batch jobs).
   - 5-column table: `Job` · `Status` · `Cloud Scheduler` · `Latest Execution` · `BigQuery Freshness` (all times in Central Time).

6. **Band 6 — GitHub Status (`.gh-card`, Identical Shared Card — Always at Bottom)**
   - Header: `GitHub Status` + `<span class="gh-slug"><owner>/<repo></span>` + single rolled-up pill (`OK` / `WARN` / `FAIL`).
   - 4-box KPI strip: `CI (main)` · `Open PRs` (`user / Dependabot`) · `Open Issues` · `Stale Merged`.
   - Two-column body:
     - Left: **Milestones** with uniform progress bars, `%`, `closed/total`, and due dates.
     - Right: **PRs & Stale Issues** queue (always showing `User PRs`, `Dependabot`, and `Stale Issues` even when `0`/none).
   - Collapsible `<details>` footer block(s):
     - **Recent CI Runs** (`Workflow`, `Ref`, `Time (CST)`, `Result`).
     - Optional collapsible **Open Issues** table when a repo wants the full issue list preserved.
