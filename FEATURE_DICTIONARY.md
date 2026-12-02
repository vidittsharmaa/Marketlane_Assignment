# MarketLane feature dictionary

The prediction cutoff `M` is 00:00 on the first day of the month, in Asia/Kolkata business time. Each lookback is a half-open interval ending strictly before `M`. The raw source contains completed sessions with a start time and duration, so session metrics are made available at their derived end time.

| Column | Definition | Lookback | Available from | No history |
|---|---|---|---|---|
| `orders_1m` | Orders placed in the window with known final DELIVERED status | 1 calendar month by placement | `status_updated_at` | 0 |
| `orders_6m` | Same count over six months | 6 calendar months by placement | `status_updated_at` | 0 |
| `spend_6m` | Merchandise line totals for `orders_6m`, excluding shipping | 6 calendar months by placement | `status_updated_at` for qualification | 0 INR |
| `recency_days` | Calendar-day difference between cutoff and placement of most recent known qualifying order | All observed history | `status_updated_at` for qualification | Missing |
| `late_3m` | Actual deliveries with `days_late > 0` | 3 calendar months by actual delivery | `delivered_at` | 0 |
| `deliveries_3m` | All actual deliveries, including deliveries of subsequently returned orders | 3 calendar months by actual delivery | `delivered_at` | 0 |
| `late_rate_3m` | `late_3m / deliveries_3m` | 3 calendar months by actual delivery | `delivered_at` | Missing when denominator is zero |
| `tickets_3m` | Support tickets opened | 3 calendar months by opening | `opened_at` | 0 |
| `open_tickets` | Tickets opened before cutoff with missing resolution timestamp or resolution at/after cutoff | All observed history | `opened_at` to add, `resolved_at` to remove | 0 |
| `rating_3m` | Arithmetic mean of submitted ratings, 1–5 | 3 calendar months by submission | `submitted_at` | Missing |
| `sessions_1m` | Distinct sessions started in the window and completed before cutoff | 1 calendar month by start | `started_at + duration_seconds` | 0 |
| `carts_1m` | Cart events from the same completed sessions | 1 calendar month by start | `started_at + duration_seconds` | 0 |
| `outreach_3m` | Outreach attempts | 3 calendar months by contact | `contacted_at` | 0 |

## Identifiers, targets, and split

| Column | Definition |
|---|---|
| `customer_id` | Synthetic customer key. Registration is strictly before the cutoff |
| `month` | Prediction month and cutoff timestamp |
| `purchased` | 1 when qualifying purchase frequency is positive |
| `purchase_frequency` | Orders placed in this month with eventual final DELIVERED status |
| `purchase_amount` | Item-line totals in INR from the same orders, excluding shipping |
| `split` | `train` for July 2024–September 2025, `holdout` for October–December 2025 |

Targets use retrospective final order status. The model uses log1p of six-month orders, delivery count, and prior-month sessions. It caps recency at 365, divides it by 30, and adds a separate missing-history indicator. The model fills missing late rate with zero and includes delivery count. The raw feature CSV retains missing recency, late rate, and ratings as blank cells.
