# V16 Prospective QC Shadow Test

- Status: **success**
- Research only: **True**
- Latest market date: **2026-12-15**
- Signal events: **4,194** across **17** signal dates
- Long / Short: **2,234 / 1,960**
- New events added on this run: **3**

## Outcome maturity

| Holding horizon | Complete events | Pending events | Invalid/unusable events |
|---:|---:|---:|---:|
| 1 sessions | 4,187 | 5 | 2 |
| 3 sessions | 4,182 | 10 | 2 |
| 5 sessions | 4,178 | 14 | 2 |
| 10 sessions | 4,045 | 147 | 2 |

## Primary portfolio view

Top 10 candidates, 5-session horizon, Base cost assumption. Returns are normalized to 10 target slots; unused slots are treated as cash. Confidence intervals are withheld until there are at least 20 scorable signal dates.

| Direction | QC group | Signal dates | Scorable | Pending | Unscorable | Mean net portfolio return/date | 95% CI | Evidence gate |
|---|---|---:|---:|---:|---:|---:|---|---|
| Long | All | 17 | 11 | 6 | 0 | 1.34% | Not available yet | Collecting; need 200 scorable dates under both cost cases |
| Long | No Unusual Volume | 17 | 11 | 6 | 0 | 1.28% | Not available yet | Collecting; need 200 scorable dates under both cost cases |
| Long | QC Clear | 17 | 11 | 6 | 0 | 1.21% | Not available yet | Collecting; need 200 scorable dates under both cost cases |
| Long | QC Flagged | 17 | 16 | 1 | 0 | -0.98% | Not available yet | Collecting; need 200 scorable dates under both cost cases |
| Long | Unusual Volume | 17 | 16 | 1 | 0 | -0.46% | Not available yet | Collecting; need 200 scorable dates under both cost cases |
| Short | All | 16 | 16 | 0 | 0 | -0.85% | Not available yet | Collecting; need 200 scorable dates under both cost cases |
| Short | No Unusual Volume | 16 | 15 | 1 | 0 | -1.26% | Not available yet | Collecting; need 200 scorable dates under both cost cases |
| Short | QC Clear | 16 | 15 | 1 | 0 | -0.43% | Not available yet | Collecting; need 200 scorable dates under both cost cases |
| Short | QC Flagged | 16 | 16 | 0 | 0 | -0.34% | Not available yet | Collecting; need 200 scorable dates under both cost cases |
| Short | Unusual Volume | 16 | 15 | 1 | 0 | 0.05% | Not available yet | Collecting; need 200 scorable dates under both cost cases |

## QC filter comparison

Top 10 QC group minus All. A positive value favors the QC group; for a QC-clear filter, the 95% paired-difference interval must be entirely above zero under both cost assumptions and there must be at least 200 paired dates.

| Direction | Comparison | Paired dates | Mean difference | 95% CI | Evidence gate |
|---|---|---:|---:|---|---|
| Long | QC Clear minus All | 11 | -0.13% | Not available yet | Collecting; need 200 paired dates under both cost cases |
| Long | QC Flagged minus All | 11 | -2.72% | Not available yet | Collecting; need 200 paired dates under both cost cases |
| Short | QC Clear minus All | 15 | 0.54% | Not available yet | Collecting; need 200 paired dates under both cost cases |
| Short | QC Flagged minus All | 16 | 0.52% | Not available yet | Collecting; need 200 paired dates under both cost cases |

## Cost assumptions

- Base: 10 bps round-trip; 3% annualized short borrow.
- Stress: 25 bps round-trip; 10% annualized short borrow.
- These are fixed sensitivity assumptions, not broker-specific costs or guaranteed execution prices.

## Interpretation

This is a prospective research-only shadow test. It does not submit orders, change ranking scores, establish calibrated probabilities, or approve a strategy for real-money trading. A promising result requires independent replication and further execution-cost review.

## Detailed files

- data/shadow/shadow_ledger.csv
- data/shadow/shadow_daily_portfolios.csv
- data/shadow/shadow_group_summary.csv
- data/shadow/shadow_qc_comparisons.csv
