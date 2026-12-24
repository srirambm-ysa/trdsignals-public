# trdsignals-public

Public archive of the **Trade Signals** daily briefing (NIFTY 500 end-of-day research) plus selected documentation.

This repository is a backup/reference archive. The application code and compute pipeline live in a separate private repository.

## What is here

- `home/YYYY/YYYY-MM-DD.json` — one archived Home snapshot per completed **post-close (18:30 IST) refresh**, keyed by the trading session the data pertains to. Each file contains:
  - `home` — the verbatim Home feed published for that session (quotes, market context, risk appetite, smart money, flows, monthly outlook, briefs, macro, policy, events, news);
  - `manifest` — a compact excerpt of that run's manifest (run id, strategy/version, regime, model counts);
  - `today` — the pre-computed Today inputs (breadth, sector leaders, index/distribution, new signal changes) used to regenerate the report exactly as of that date;
  - archive metadata (`as_of`, `run_date`, `archived_at`, `archive_schema`).
- `home/index.json` — index of archived sessions (regime, Red/Amber/Green backdrop, model counts, data-health flags, file hash and size).
- `docs/` — selected public documentation (added over time).

PDF / HTML / Markdown briefing reports are **generated on demand** from these JSON files and are not stored here. Morning (07:45 IST) snapshots are excluded by design.

## Important

- Research output only; **not investment advice**, a recommendation, or an order.
- The model's `BUY` / `HOLD` / `SELL` states come from the rule engine; Home context is display-only and never changes signals.
- Headlines are stored as title / source / time / link / tags only; article text is not copied.
- Sources: NSE, NIFTY Indices, AMFI, SEBI, BLS, MoSPI, Indeed Hiring Lab, Footnote WARN aggregates (CC BY 4.0), Info Edge Naukri JobSpeak, public RSS feeds, yfinance, Federal Reserve and RBI. Sources are named in each report.
- Archived values reflect public sources as of each session and may be revised later by the original publishers.
- A snapshot is written only after a completed post-close refresh; it is keyed by the trading session the data pertains to (which equals the run date on a normal trading day).
