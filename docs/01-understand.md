# 01 · Understand TradeCoach

## Problem statement

Retail traders can record every trade and still miss repeated execution habits until losses make those habits obvious. A trade journal shows what happened one trade at a time. TradeCoach should show which behaviours recurred this week, which exact executions triggered each finding, and one measurable habit to practise next week. A finding describes a sequence in the log. The trader confirms whether it reflects a mistake in their strategy.

## Target users and personas

The initial audience is self-directed retail traders in Indian cash equities and crypto futures who can export executed trades. These personas are hypotheses for discovery.

| Persona | Trading context | Pain point | What they need from a weekly review |
| --- | --- | --- | --- |
| Aditi, NSE intraday equity trader | Trades before work and between meetings | Remembers the loss but overlooks the larger re-entry minutes later | The loss, next entry, elapsed time and size ratio in one place |
| Ravi, part-time equity swing trader | Holds delivery positions for days and exits in pieces | Remembers winning trades and misses how much longer losing positions stay open | Comparable holding times, with partial exits grouped into a single position episode |
| Neha, Delta Exchange India futures trader | Trades perpetuals around a day job | Several rapid entries and late-night sessions blur together in her journal | A count of genuine new entries and a timestamped view of when they cluster |

Shared pain points include manual sorting and reconciliation, fragmented broker histories, hindsight bias, and vague journal takeaways that are hard to practise or evaluate.

## Measurable success

Proposed pilot targets for 12 traders across both venues over six weeks:

- At least 90% of supported, complete CSV uploads produce a first report within five minutes of upload, including any mapping confirmation.
- Every flagged occurrence links to all supporting source fills and shows the observed value and rule threshold. At least 80% of reviewed occurrences are rated accurate and relevant by the trader.
- At least 9 of 12 traders can identify one recurring behaviour and restate the report's suggested habit immediately after their first review.
- Among traders with at least five eligible opportunities in each period, at least 60% reduce their selected behaviour's trigger rate by at least 25% relative to weeks 1–2 in weeks 5–6. Use occurrences per eligible opportunity and report participation and eligibility counts alongside the rate.

## Eight trade-log patterns

### Measurement conventions

Replay fills within each account/source and instrument in verified execution order. An episode starts when a flat position opens and ends when it returns to flat. Split a reversal fill into a closing leg and a new entry leg and retain the parent fill ID for both. The opening size is the absolute opening quantity from the first opening order's fills within that episode, including partial fills of that order. An add order is a distinct subsequent order with an opening-side fill while the position is already open, counted once by order ID, including when it first fills at the same timestamp as the opening fill if execution order is known. Compare quantities only within the same instrument and unit.

Use gross realised execution P&L on completed episodes. For cash equities and supported linear futures, its sign is the sign of total sell proceeds minus total buy cost using a constant positive multiplier. Break-even counts as neither a win nor a loss. Exclude fees and funding from this classification. Use elapsed time for intervals and Asia/Kolkata for calendar dates and clock windows. Attribute entry and add events to their event week and completed-episode observations to their close week. Weeks start Monday at 00:00 IST. Skip rules where required history, ordering or fields are ambiguous, and display coverage. Thresholds below are pilot defaults.

| # | Pattern | Testable trigger and evidence |
| --- | --- | --- |
| 1 | Rapid size-up after loss (revenge-trading proxy) | The immediately preceding closed episode on the same account and instrument has negative gross P&L. A new episode opens more than 0 and at most 15 minutes after that close, with opening size at least 1.5× the lost episode's opening size. Cite both episodes and their opening orders. |
| 2 | High entry count (overtrading proxy) | The sixth new episode opens in the same account on one IST date, across instruments. Flag once per account-day and cite all episode openings that day. Adds and partial fills do not count as separate entries. |
| 3 | Rapid profit-taking | A completed episode has positive gross P&L and elapsed open-to-close time at most five minutes. Cite all episode fills. This measures holding time and cannot establish missed upside. |
| 4 | Holding losers longer | A completed losing episode lasts at least twice the median holding time of the five most recent profitable episodes in the same account and instrument that closed strictly before it opened. Require a positive median and all five winners. Cite the losing episode and all five benchmarks. |
| 5 | Opening outside a clock window | For crypto futures, an episode opens at or after 23:00 or before 06:00 IST. Flag each episode and cite its opening fill. This default identifies late-night entries. A claim about the trader's actual planned hours requires their schedule. |
| 6 | Adding at an adverse price | An add order's first opening-side fill is at least 1% below the volume-weighted average of all preceding opening-side fills in the current long episode, or at least 1% above that average for a short. Flag once per add order and cite the benchmark fills and the triggering fill. |
| 7 | Repeated same-instrument entries | The current episode is at least the third opening on the same account and instrument in the trailing 60 minutes, including the current opening and excluding openings exactly 60 minutes earlier. Flag qualifying openings and cite the openings in that window. |
| 8 | Continuing after a losing streak | On one IST date within an account, a third consecutive completed episode closes at a gross loss. A new episode then opens strictly after that close on the same date, before any win or break-even close. Flag the first qualifying entry per streak. Cite the three loss episodes immediately preceding that entry and the new opening. |

## Minimum CSV input

UTF-8 with a header and one executed fill per row. The import context supplies the venue, a pseudonymous account key, and the export coverage. Start from verified flat inventory per instrument or provide enough prior fills to reconstruct it. A file starting with carry-in inventory cannot establish that history by itself.

| Column | Type | Meaning |
| --- | --- | --- |
| `fill_id` | Nonempty string | Stable execution identifier within the account, source and instrument scope. Preserve leading zeroes. |
| `order_id` | Nonempty string | Stable order identifier within the same scope. Groups partial fills. |
| `executed_at` | ISO 8601 datetime with explicit UTC offset | Fill execution time. Preserve original precision. |
| `instrument_id` | Nonempty string | Venue-qualified instrument identity. Include exchange/segment for equities and exact product for futures. |
| `side` | Enum `buy`, `sell` | Execution direction. |
| `quantity` | Positive decimal | Shares for equities or contracts for futures, using a consistent unit per instrument. |
| `price` | Positive decimal | Fill price in the instrument's quote currency, with currency and contract metadata supplied by the instrument mapping. |

Optional verified execution sequence resolves timestamp ties when fill ordering matters. Identical repeated imports deduplicate by scoped fill identity. Conflicting rows with the same identity need resolution. Retain source file and row references for each accepted fill. Venue adapters must establish position scope, quantity unit, and timestamp timezone before replay.

## Export mapping plan

| Canonical field | Zerodha Console Tradebook | Delta Exchange India Fill History |
| --- | --- | --- |
| IDs | Map trade/execution ID and order ID, retaining both as strings. | Map execution/fill ID and order ID. Verify whether IDs use separate product scopes. |
| Timestamp | Map exchange execution date and time, using IST only after the export's timezone is confirmed. | Map fill creation/execution time. Confirm the CSV timezone or epoch unit and preserve precision. |
| Instrument | Combine exchange, equity segment and symbol or a stable instrument ID. Resolve aliases with verified instrument metadata. | Map product ID or full contract symbol to exact futures product and verify linear contract sizing and quote currency. |
| Side, quantity and price | Map buy/sell, executed shares and execution price. | Map buy/sell, executed contract count and execution price. Verify whether the file reports contracts or underlying quantity. |

- **Zerodha.** Download Console → Reports → Tradebook as CSV for the equity segment. Ordinary tradebook rows drive replay. Reconcile or exclude histories affected by transfers or corporate actions using opening inventory and the external tradebook where applicable. Stitch overlapping exports using scoped fill IDs. Zerodha documents a 365-day download limit. [Zerodha Tradebook download guide](https://support.zerodha.com/category/console/reports/other-queries/articles/where-can-i-see-all-the-trades-i-ve-taken-for-a-particular-period).
- **Delta Exchange India.** Download Transaction Logs → Fill History as CSV. Use Assets History as a separate reconciliation source for fees, funding and settlements if needed. Check liquidation and settlement execution coverage before trusting position reconstruction. The official API documents a fills CSV export but gives no response column schema. [Delta export guide](https://www.delta.exchange/support/solutions?articleId=80001216533&categoryId=80000464974&folderId=80000720764), [Delta API documentation](https://docs.delta.exchange/).
- Before implementation, obtain anonymised sample exports from each venue, store them in `backend/tests/fixtures/` (real exports stay in the git-ignored `data/raw/`), and verify exact headers, timezone, ID scope, and quantity semantics. Validate the mapping against known partial fills, overnight positions and reversals, and reconcile resulting positions with source records. Make unsupported variants and incomplete coverage visible in reports.

## Open questions

- Which habit should the weekly report prioritise when multiple patterns trigger? How should traders adjust thresholds for different strategies?
- Should equity intraday and delivery accounts with separate books be reviewed together or separately? How many users have incomplete opening inventory or need separate futures position books?
- What onboarding information will users share for planned trading hours and known strategy-driven entries?
- How much historical data will users provide, and what minimum sample size makes duration comparisons useful?
- Can sample exports distinguish user-initiated orders from liquidation or settlement and reconstruct position-changing events reliably?

## Risks

- Legitimate scaling, scalping or late-night strategies can trigger rules. Show thresholds, exact fills and a way to mark a finding irrelevant.
- Missing fills, corporate actions, ambiguous timestamps and duplicate imports can fabricate episodes. Surface data gaps and suppress affected rules where replay cannot be verified.
- Fees and funding can change the economic result. Label this stage's classification as gross execution P&L.
- CSVs may contain account identifiers and sensitive history. Minimise collected fields and define retention, deletion and access controls before collecting pilot data.
- Falling trigger rates can reflect reduced trading or changed strategy. Track eligible opportunities and avoid treating lower counts or higher P&L as proof of a coaching effect.
