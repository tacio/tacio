# Tacio Medeiros

**Senior Data Engineer** · data platforms and recommender systems in production · 12 years

I build data systems people can trust: tested models, reproducible numbers, and pipelines that are cheap to run and safe to rerun. I spent most of my career on recommendation and search pipelines (Chaordic, Linx), then built Databricks and Spark pipelines for logistics, and most recently owned the data platform at a Bitcoin fintech (AWS, Rust, PostgreSQL).

- **Cut the recommendation team's AWS cost from 15–18k to 6k USD a month.** At Linx I led 4 data engineers rebuilding 12 recommender jobs for 100+ e-commerce clients, and shipped a new content-based recommender (sparse embeddings in Spark, NxN cosine similarity on Ray) that covered catalogs of 10M+ products in about 2 hours.
- **Made a 24–50 hour recommendation run finish in under 8 hours.** I moved the jobs from Hadoop MapReduce to PySpark on Amazon EMR with Airflow, and verified 11 rewrites output-identical before cutover.
- **Rebuilt a transaction ledger with no API or export.** I replayed a fintech module's events in Rust and matched hourly balance snapshots exactly. The ledger fed monthly closes, yearly audits and investor KPIs.

Brazil (UTC−3) · open to remote senior and staff data engineering roles · English, Portuguese, French · [LinkedIn](https://www.linkedin.com/in/taciomedeiros)

## Featured: Cadence

[![Cadence dashboard: DAU, WAU, MAU and user lifecycle over GH Archive](https://raw.githubusercontent.com/tacio/cadence/main/docs/dashboard.png)](https://github.com/tacio/cadence)

**GitHub, measured like a startup.** DAU/WAU/MAU, retention and churn over 165M user-days of GH Archive, built with BigQuery, dbt and dbt Charts.

- **0.73 GiB billed per daily run.** Incremental dbt models reload two days of a 165M-row table, and any query without a date filter fails instead of scanning it all.
- **A broken source, caught and measured.** GH Archive's daily totals looked steady in 2026, but the event mix and independent star counts showed it was losing most events. I moved the analysis to the last months before the break.
- **Exact rolling distinct counts in one pass**, instead of expanding 165M rows into 4.6B.
- **68 dbt tests**, including business-rule invariants such as DAU ≤ WAU ≤ MAU and lifecycle states that always add up.

[Dashboard](https://tacio.github.io/cadence/dashboard/) · [dbt docs and lineage](https://tacio.github.io/cadence/dbt/) · [Repository](https://github.com/tacio/cadence)

## More engineering

| Project | What it shows | Stack |
| --- | --- | --- |
| [ed521rs](https://github.com/tacio/ed521rs) | Performance engineering: a fast, fuzzed signature verifier published to PyPI and crates.io, with an OpenSSF Scorecard | Rust, SIMD, PyO3 |
| [ByteWaves](https://github.com/tacio/bytewaves) | Signal processing with tests and CI: an acoustic modem with MFSK, Reed–Solomon and adaptive equalization | Python |
| [Esper](https://github.com/tacio/esper) | ML research: a neuro-symbolic reasoning engine evaluated on held-out ARC-AGI 2 tasks | Mojo |

## Stack

- **Data:** Python, SQL, PySpark, dbt, Airflow, DuckDB, Ray
- **Platforms:** AWS (EMR, EKS, RDS, S3), Databricks, BigQuery, PostgreSQL, Terraform, Argo CD
- **Also:** Rust, Mojo

## Off the clock

I like unusual interfaces: [Joyboard](https://github.com/tacio/joyboard) turns a game controller into a keyboard, [Amountomatic](https://github.com/tacio/amountomatic) studies how people type money amounts, and [Sixty Four](https://github.com/tacio/sixtyfour) is a font that makes base64 readable by eye.
