<div align="center">

<a href="https://aominhtam-portfolio.vercel.app/">
  <img src="https://aominhtam-portfolio.vercel.app/images/og-cover.png" alt="Ao Minh Tâm — Data Analytics & Engineering Portfolio" width="760" />
</a>

# Hi there, I'm Ao Minh Tâm 👋

**Data Analytics & Engineering · Aspiring Analytics Engineer · Ho Chi Minh City, Vietnam**

> **Just do it.** Ship data, learn fast, iterate.
> *(VI: Cứ làm đi. Chỉ có làm mới có cơ hội thành công.)*

[![Portfolio](https://img.shields.io/badge/Portfolio-Live_Website-60a5fa?style=for-the-badge&logo=vercel&logoColor=0a0c10)](https://aominhtam-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Book_a_chat-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ao-minh-tam/)
[![Credential](https://img.shields.io/badge/dbt_Labs-Verified_Credential-FF694B?style=for-the-badge&logo=dbt&logoColor=white)](https://credentials.getdbt.com/daf3523f-38ca-48fe-9b95-548d6ca7da8d)
[![Email](https://img.shields.io/badge/Email-aominhtam%40gmail.com-1a202c?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aominhtam@gmail.com)

</div>

---

I am a **Third-Year IT Undergraduate** (2024 – Expected 2028) at Ho Chi Minh City University of Natural Resources and Environment (HCMUNRE), focused on **Data Analytics (DA)** and **Data Engineering (DE)**. I bridge cloud ELT pipelines and business analytics using **SQL**, **Python**, **Power BI**, **AWS**, **Snowflake**, **Airflow 3**, and **dbt Core** to deliver reliable, decision-ready datasets.

### 🛠️ Tech Stack & Tooling

| Domain | Technologies & Libraries |
| :--- | :--- |
| **Data Analytics & BI** | `SQL (Joins, CTEs, Window Functions)` • `Python (Pandas, NumPy, SciPy, mlxtend)` • `Power BI (DAX, Power Query)` • `Microsoft Excel` |
| **Visualization & Methods** | `Plotly (Sankey, Funnel)` • `Seaborn` • `Matplotlib` • `squarify` • `RFM` • `Cohort Retention` • `Apriori` • `Pareto ABC` • `IQR Auditing` |
| **Cloud & Warehousing** | `AWS (CloudFormation IaC, S3 Versioning, SQS + DLQ, CloudWatch, SNS, Redshift Serverless, IAM)` • `Snowflake Data Cloud` • `DuckDB ($0 Dual-Target)` |
| **Orchestration, Modeling & CI** | `Apache Airflow 3 (AssetWatcher, Astro CLI, Cosmos)` • `dbt Core & MetricFlow Semantic Layer` • `Kimball Star Schema` • `Docker` • `GitHub Actions CI (Ruff, cfn-lint, SQLFluff, Pytest)` |

---

### 📜 Credentials & Training

* 🏅 **[dbt Fundamentals — Verified Credential](https://credentials.getdbt.com/daf3523f-38ca-48fe-9b95-548d6ca7da8d)** — *Issued by dbt Labs (Credential ID: `daf3523f-38ca-48fe-9b95-548d6ca7da8d`)*  
  *Verified course completion credential demonstrating core competency in modular SQL models, incremental materializations, automated schema/data quality testing, and DAG lineage documentation using dbt Core and dbt Cloud.*
* 🎓 **[AI Career Readiness Training — Certificate of Completion](https://aominhtam-portfolio.vercel.app/images/certs/asean_ai_career_readiness.jpg)** — *Organised by ASEAN Foundation, supported by LinkedIn (`ASEAN Ahead`, Nov 2026)*  
  *Certificate of Completion for structured training in practical AI fluency, prompt workflows, and digital career readiness.*

---

### 📂 Featured Open-Source Technical Projects

#### 🏗️ 1. Cloud Data Engineering Pipelines
* **[aws-data-pipeline](https://github.com/AOMINHTAM/aws-data-pipeline)** · *([Case Study](https://aominhtam-portfolio.vercel.app/projects/aws-data-pipeline.html))* *(V5.4.0 — CloudFormation IaC, Event-Driven ELT, Star Schema & MetricFlow)*
  * *Stack: AWS (CloudFormation, S3, SQS + DLQ, CloudWatch, SNS, Redshift Serverless, IAM), Airflow 3 (`AssetWatcher`, Cosmos), dbt Core & MetricFlow, DuckDB ($0), Docker, SQLFluff, Pytest*
  * Provisioned declarative AWS CloudFormation IaC (15 core + 4 conditional resources) ingesting **99,441 Olist orders** (`112,650` items, `96,096` unique buyers). Replaced cron polling with **Airflow 3 `AssetWatcher`** (`20s` SQS Long Polling, 0 empty runs), S3 `VersionId` copy pinning + hex `sequencer` ordering, Two-Phase DB-atomic `TEMP TABLE` swaps, `ops.pipeline_ingestion_audit` + Safe ACK (`900s`), SQS DLQ (`maxReceiveCount=3`), 4 CloudWatch Alarms + SNS email. Built a **2-Fact / 3-Dim Kimball Star Schema** (`DISTKEY`/`SORTKEY`) + **36-metric dbt MetricFlow Semantic Layer** across **Redshift Serverless & DuckDB (`$0`)** — **LIVE-verified** (`161` 3-layer dbt tests; Redshift full-refresh `PASS=74` & incremental `PASS=63`; DuckDB `PASS=174, WARN=1`) plus `28/28` unit tests, `5/5` DAG pytests, `Ruff`, `cfn-lint`, and `SQLFluff` in CI.
* **[dbt-snowflake-data-pipeline](https://github.com/AOMINHTAM/dbt-snowflake-data-pipeline)** · *([Case Study](https://aominhtam-portfolio.vercel.app/projects/data-pipeline.html))*
  * *Stack: Snowflake, dbt Core, Apache Airflow (Astronomer Cosmos), Docker, Python, SQL*
  * Automated cloud ELT platform orchestrating Snowflake transformations via containerized Airflow &amp; Astronomer Cosmos inside an isolated `dbt_venv` on TPC-H benchmark data, materializing Medallion Staging &amp; pre-joined Kimball Star Schema marts with automated schema/referential checks.

#### 📊 2. Commercial Analytics & Customer Intelligence
* **[customer-rfm-segmentation-analysis](https://github.com/AOMINHTAM/customer-rfm-segmentation-analysis)** · *([Case Study](https://aominhtam-portfolio.vercel.app/projects/rfm-segmentation.html))*
  * *Stack: Python, Pandas, NumPy, Seaborn, squarify*
  * Quantile RFM segmentation (`pd.qcut`, snapshot `2024-01-01`, distinct `OrderID.nunique()`, gross `Sales`) across **51,290 line-items** (`25,728` unique orders, `17,415` customers, 2020–2023 simulated dataset). Showed top 2 tiers (&lt;29% of users) generate &gt;53% of revenue (`Champions`: 13.56% users / 32.8% revenue), isolated 833 *Cant-Lose* accounts (4.78% users, 10.0% value), and formulated A/B-testable campaign hypotheses.
* **[abc-inventory-analysis](https://github.com/AOMINHTAM/abc-inventory-analysis)** · *([Case Study](https://aominhtam-portfolio.vercel.app/projects/abc-inventory.html))*
  * *Stack: Python, Pandas, NumPy, Seaborn, Matplotlib, IQR Anomaly Auditing*
  * Pareto ABC profitability segmentation across **51,290 transactions** (`25,728` orders, `17,415` accounts, 2020–2023, using the dataset's pre-computed `Profit` column), finding 12.94% of Group A VIPs (2,254 users) generate 80% of cumulative profit. Audited a 500-gift budget shortfall (1,754 gap) to propose a measurable tiered physical-plus-digital retention pilot.
* **[cohort-retention-analysis](https://github.com/AOMINHTAM/cohort-retention-analysis)** · *([Case Study](https://aominhtam-portfolio.vercel.app/projects/cohort-retention.html))*
  * *Stack: Python, Pandas, NumPy, Seaborn, Matplotlib*
  * Time-based cohort retention heatmaps across B2B/B2C segments (51,290 transactions, 2020–2023) exposing a 1%–3% Month-1 drop-off cliff. Eliminated left-truncation bias by anchoring `FirstPurchaseDate` globally across `df_sales` and observed B2B cyclical restock bumps (5%–6% at Months 5 and 8).

#### 🛒 3. E-Commerce Diagnostics, Funnels & Network Flows
* **[product-conversion-funnel-analysis](https://github.com/AOMINHTAM/product-conversion-funnel-analysis)** · *([Case Study](https://aominhtam-portfolio.vercel.app/projects/product-funnel.html))*
  * *Stack: Python, Plotly (Funnel), Pandas, NumPy, Seaborn*
  * Sequential unique-session conversion funnels (`/products` &rarr; PDP &rarr; `/cart` &rarr; Order Confirmation `/thank-you-for-your-order`) across **261,231 catalog sessions** (472,871 sitewide sessions, 32,313 orders; Maven Fuzzy Factory, 2012–2015). Calculated Net Revenue After Refunds, uncovered the *"Love Bear Paradox"* (10.0% catalog share vs. 55.6% cart-add rate) and ~66% cart-to-order drop-off, proposing A/B recovery flows.
* **[user-journey-sankey-analysis](https://github.com/AOMINHTAM/user-journey-sankey-analysis)** · *([Case Study](https://aominhtam-portfolio.vercel.app/projects/user-journey-sankey.html))*
  * *Stack: Python, Plotly (Sankey), Pandas, NumPy*
  * Interactive Plotly Sankey DAGs across **1.18M+ pageview records** (`261,231` engaged multi-page sessions out of `472,871` total sessions, `32,313` orders). Eliminated circular DAG crashes via `.rank()` prefixes, reduced join RAM bloat with `usecols` and pre-aggregation, and pinpointed mobile drop-off and cross-sell paths (`Mr. Fuzzy -> Love Bear`).
* **[market-basket-analysis](https://github.com/AOMINHTAM/market-basket-analysis)** · *([Case Study](https://aominhtam-portfolio.vercel.app/projects/market-basket.html))*
  * *Stack: Python, mlxtend (Apriori), TransactionEncoder, Pandas, NumPy, Seaborn*
  * Apriori association rules mining (0.5% min support) with basket deduplication across `25,728` baskets preventing OOM crashes. Surfaced high-affinity cross-sell pairs (Lift up to 4.25, 45% confidence) to design A/B bundle hypotheses.
* **[pareto-revenue-analysis](https://github.com/AOMINHTAM/pareto-revenue-analysis)** · *([Case Study](https://aominhtam-portfolio.vercel.app/projects/pareto-revenue.html))*
  * *Stack: Python, Pandas, NumPy, Matplotlib, Seaborn*
  * Quantified SKU-level Net Revenue After Refunds across **32,313 orders** (Maven Fuzzy Factory, 2012–2015) using Pareto 80/20 `cumsum` curves. Validated that 3 core SKUs drive ~82% of net revenue (with 1 flagship SKU holding 45.2% concentration risk).

---

### 📈 GitHub Analytics & Activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=AOMINHTAM&theme=tokyonight" alt="Ao Minh Tâm's GitHub Profile Details &amp; 12-Month Contribution Graph" width="96%" />
</p>
<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=AOMINHTAM&show_icons=true&theme=tokyonight&hide_border=true&title_color=60a5fa&icon_color=60a5fa&count_private=true&hide_rank=true&hide=issues,contribs&show=prs_merged,prs_merged_percentage" alt="Ao Minh Tâm's GitHub Stats" width="48%" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=AOMINHTAM&layout=compact&theme=tokyonight&hide_border=true&title_color=60a5fa&hide=html,css" alt="Top Languages" width="48%" />
</p>

---

<div align="center">

💬 **Book a chat:** [linkedin.com/in/ao-minh-tam](https://www.linkedin.com/in/ao-minh-tam/) · 🌐 **Portfolio (source of truth):** [aominhtam-portfolio.vercel.app](https://aominhtam-portfolio.vercel.app/)

<sub><i>📍 Ho Chi Minh City, Vietnam • Open to Data Analyst, Data Engineer &amp; Analytics Engineer Intern Opportunities — Just do it.</i></sub>

</div>
