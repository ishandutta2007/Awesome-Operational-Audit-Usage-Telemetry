# Awesome-Operational-Audit-Usage-Telemetry

## Top Operational Audit & Usage Telemetry Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Warehouse Cost Observability, Query Telemetry & Self-Hosted Audit Engines*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Operational Audit & Usage Telemetry**. These tools expose what is actually happening inside your data platform—who ran which query, what it cost, which tables are hot, where credits are leaking, and which jobs failed—so platform teams can govern spend, troubleshoot performance, and audit access without waiting for a monthly invoice.



**Examples** include Databricks System Tables, Snowflake Account Usage, BigQuery Information Schema, Datadog, Monte Carlo, Acceldata, Select Star, Keebo, Chaos Genius, Slingshot, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence at the warehouse-telemetry and cost-optimization layer**, though the tools solve different problems. **olly-core** provides a data observability framework monitoring schema changes, volume anomalies, freshness, cost spikes, and unused tables across DuckDB, Postgres, BigQuery, and Snowflake . **ducklens** scores how much of a Snowflake or BigQuery bill could run on a single DuckDB machine, anchored to metered invoices . **bqtop** is a terminal dashboard showing BigQuery jobs, principals, hot tables, and daily spend against quotas in real time . The gap versus SaaS is **autonomous optimization and cross-platform governance**—Keebo continuously tunes warehouse settings with automated backoffs , Acceldata traces AI agent prompts and tool calls across hybrid estates , and Monte Carlo correlates query logs with pipeline breaks at enterprise scale .



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms



- **[Databricks System Tables](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/)**  

  Account-hosted analytical store of operational data in the `system` catalog, requiring Unity Catalog . **Key tables**: **Audit logs** (`system.access.audit`, 395-day free retention, regional for workspace events, global for account events); **Billable usage** (`system.billing.usage`, indefinite retention, global) . **Free to use**—you pay only for compute to query them; retention beyond 395 days incurs storage charges in DSUs . Account admins configure retention from **30 to 3,650 days** . **Best for**: Databricks customers wanting native cost, audit, and usage telemetry without external tooling.



- **[Snowflake Account Usage](https://docs.snowflake.com/en/sql-reference/account-usage)**  

  Shared `SNOWFLAKE` database exposing historical usage and metadata via secure data sharing . **Key views**: `QUERY_HISTORY`, `WAREHOUSE_METERING_HISTORY`, `MATERIALIZED_VIEW_REFRESH_HISTORY`, `QUERY_ACCELERATION_HISTORY`, `DATABASE_REPLICATION_USAGE_HISTORY`, `STORAGE_USAGE`, `LOGIN_HISTORY`, `TASK_HISTORY` . **Access control**: `USAGE_VIEWER` for usage views; `GOVERNANCE_VIEWER` for `QUERY_HISTORY` and `CONTACTS`; `SECURITY_VIEWER` for `LOGIN_HISTORY`; `USAGE_ADMIN` for cost management features . **Best for**: Snowflake customers wanting SQL-queryable cost and usage telemetry without third-party agents.



- **[BigQuery Information Schema](https://cloud.google.com/bigquery/docs/information-schema-jobs)**  

  `INFORMATION_SCHEMA.JOBS` and `JOBS_TIMELINE` views exposing job history, slot usage, bytes processed, and performance insights . Query examples cover load/extract/copy job monitoring, bytes processed per day, and slot usage per millisecond . **Best for**: BigQuery customers wanting SQL-native job and cost telemetry.



- **[Datadog](https://www.datadoghq.com/)**  

  Observability governance with **Audit Trail** (user actions, API key creation spikes), **Usage Attribution** (team/resource-level spend via tags), **Cloud Cost Monitoring** (historical comparisons, thresholds, anomaly detection, forecasts), and **Governance Console** (tagging coverage, cost/access policies) . **Best for**: organizations wanting governance across observability spend and access.



- **[Monte Carlo](https://www.montecarlodata.com/)**  

  Data + AI observability covering the entire pipeline—**query logs, ETL system alerts, delta history** correlate system errors to pipeline breaks; **query change detection** and dbt/GitHub integrations catch breaking code changes in CI/CD; **AI observability** evaluates prompt alignment and answer relevancy . SOC 2/3 Type II and ISO 27001:2022 compliant; customer-hosted deployments available . **Best for**: enterprises wanting end-to-end data and AI reliability with regulatory compliance.



- **[Acceldata](https://www.acceldata.io/)**  

  **xLake Data Platform** with **AI Observability** tracing every prompt, model call, tool invocation, and retrieval step across **hybrid estates** (on-prem and multi-cloud) without centralizing data . Includes **continuous evaluation** (hallucination, answer relevance, context precision), **token/cost/latency visibility** by project/model/version, and **governance/runtime safety** (PII detection, masking, policy checks in traces, audit of AI usage) . **Best for**: enterprises running AI agents across hybrid data estates needing unified data and AI governance.



- **[Select Star](https://www.selectstar.com/)**  

  Intelligent data discovery platform connecting to warehouses and BI tools to fetch **metadata, query history, and activity logs** . **Query parser** analyzes what data exists and how it's used; **popularity** calculated from query history orders tables/columns/dashboards by usage; **lineage** shows dependencies and downstream use . **Best for**: teams wanting usage-based data discovery and documentation.



- **[Keebo](https://keebo.io/)**  

  **Autonomous data warehouse optimization** for Snowflake and Databricks—continuously monitors and dynamically optimizes warehouse size, auto-spend time, and cluster count with **automated backoffs** when workload spikes or query queues increase . Claims **27% average verified cost savings**, **3,000+ engineering hours saved per year**, and **50–70% savings on customer engagement application usage** . Setup ~30 minutes; uses usage metadata only . **Best for**: teams wanting set-and-forget warehouse cost optimization without manual tuning.



- **[Chaos Genius](https://docs.chaosgenius.io/)**  

  DataOps observability for **Snowflake cost reduction and query optimization**. **Cost Explorer** across warehouse compute, PIPE, search optimization, auto-cluster, storage, and data transfer; **Warehouse Optimization** (utilization, idle credits, spillage, queue times) with right-sizing recommendations; **Query Performance** across hundreds of millions of queries; **Table Storage** insights for unused tables; **User Governance** by role and user . **Best for**: Snowflake teams wanting deep cost and query performance analytics.



- **[Slingshot](https://www.slingshotapp.io/)**  

  All-in-one digital workplace with **dashboards, AI analytics, data catalog, and project management**. Real-time performance visibility, ML-powered trend prediction, data blending across sources, and embedded security/compliance . **Best for**: teams wanting analytics embedded in project and task workflows.



## Open-Source GitHub Projects



- **[olly-core](https://pypi.org/project/olly-core/)**  

  Open-source **data observability framework** monitoring warehouses for schema changes, volume anomalies, freshness, cross-source integrity, cost spikes, unused tables, and contract violations . **Supported backends**: DuckDB, Postgres, BigQuery, Snowflake (via Ibis) . **Checks**: **Schema** (added/removed tables/columns, nullability); **Volume** (EWMA or z-score over snapshot history); **Freshness** (tables not updated within threshold); **Integrity** (row count or hash mismatches between source and target); **Contracts** (Python contract violations); **dbt integration** (run_results.json, test failures, execution time changes, DDL changes); **Usage** (unqueried tables, BigQuery only); **Cost** (query cost spike, BigQuery only) . **Lightweight by default**: schema checks are metadata-only; state stored in local SQLite (`~/.olly/state.db`) or warehouse . **Configuration** via `olly.toml` with per-connection selection globs, overrides, and thresholds . **Best for**: teams wanting a lightweight, multi-warehouse observability framework with snapshot-based anomaly detection.



- **[ducklens](https://pypi.org/project/ducklens/)**  

  Open-source (MIT) tool that **scores how much of a Snowflake or BigQuery bill could run on a single DuckDB machine** . Reads query history and metered invoices locally—**nothing leaves your machine**, never sees a credential . **Scoring logic**: a query fits unless a flag says otherwise—**spill larger than local disk**, warehouse-specific SQL that won't port, **sustained high concurrency**, multi-cluster scale-out, long queue times, stored procedures, and high-frequency writes . **Spill decides it**—DuckDB is out-of-core and spills to NVMe, so a query is held only when spill exceeds disk, never for large scan alone . **Real-data validation**: over Snowset's 68.7M real Snowflake queries across ~2,050 warehouses on a 256GB RAM / 7.5TB NVMe machine, **71% of query compute is in single-machine range** . **Demo**: synthetic history shows **39% of a $112K/yr Snowflake bill ($43K/yr) is movable query compute** . **Best for**: teams evaluating whether DuckDB can absorb a meaningful share of warehouse spend.



- **[bqtop](https://pypi.org/project/bqtop/)**  

  Open-source **terminal dashboard** showing who is running what on BigQuery projects right now, what it costs, which tables are hot, and where today's spend stands against quotas and budgets . **Panels**: summary (jobs, running, errors, cache-hit ratio, bytes billed, cost, slot-hours), timeline (cost per time bucket), principals (who), projects (where, with quota/budget %), hot tables (which tables money goes to), and live jobs stream . **Sources**: `INFORMATION_SCHEMA.JOBS_BY_*` (running jobs visible) or routed **audit logs** (for setups where `jobs.listAll` isn't available everywhere) . **Pricing**: auto-prices each job by how it ran—slot-hours in a reservation or bytes billed on demand . **Quotas**: daily dollar budgets per principal/project, cells turn yellow at 60% and red at 90% . **Cost to run**: under $1/month on `information_schema` at 60s refresh . **Best for**: BigQuery teams wanting an `htop`-style live cost and job dashboard.



### Additional Strong Open-Source Options



- **None identified beyond olly-core, ducklens, and bqtop for warehouse usage telemetry and cost observability.** The search results do not surface other open-source projects with comparable query-history analysis, anomaly detection, or cost-scoring capabilities.



**Frameworks for building custom systems**: For **multi-warehouse observability with snapshot-based anomaly detection**, **olly-core** covers schema, volume, freshness, integrity, contracts, dbt, usage, and cost checks across DuckDB, Postgres, BigQuery, and Snowflake . For **evaluating DuckDB migration potential**, **ducklens** scores query history against metered invoices with spill-based logic . For **live BigQuery cost and job monitoring**, **bqtop** provides an `htop`-style terminal dashboard with budgets and quotas . **No open-source project provides autonomous warehouse tuning with automated backoffs** equivalent to Keebo , or **AI agent tracing and continuous evaluation** equivalent to Acceldata's AI Observability . Open-source gives you visibility and scoring; commercial platforms give you autonomous optimization and cross-layer AI governance.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Support



If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Sponsoring** the maintainer

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

---


## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Telemetry sources vs. optimization platforms are distinct**: Databricks System Tables, Snowflake Account Usage, and BigQuery Information Schema are **native telemetry stores**—they expose raw operational data but do not optimize anything. Keebo and Chaos Genius are **optimization platforms**—they read telemetry and act on it. Open-source tools like olly-core and bqtop **read and report**; they do not auto-tune warehouses .

- **Open-source coverage is warehouse-cost-centric**: olly-core, ducklens, and bqtop focus on **cost, usage, and data health**. **No open-source project matches Acceldata's AI agent tracing** (prompt/model/tool/retrieval spans, hallucination evaluation, token cost by project) or **Monte Carlo's end-to-end pipeline observability** at enterprise scale .

- **System table access requires Unity Catalog**: Databricks system tables can only be accessed from a Unity Catalog-enabled workspace, though they include data from non-Unity-Catalog workspaces in the same region . Snowflake `ACCOUNT_USAGE` views require specific database roles (`USAGE_VIEWER`, `GOVERNANCE_VIEWER`, `SECURITY_VIEWER`) .

- **ducklens reads metered invoices, not estimates**: Its cost figures are anchored to `METERING_DAILY_HISTORY` and calibrated so per-query numbers add back up to what was billed . It runs locally—no credentials leave your machine .



---



**Made for data platform engineers, FinOps analysts, and developers evaluating warehouse telemetry and cost observability infrastructure.**  

Let's be honest about the gap between open-source warehouse telemetry and commercial autonomous optimization.
