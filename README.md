## Aditya Ranjan

**Data Analyst | SQL · Excel (VBA, Power Query) · Power BI · Python · Tableau · Databricks · Alteryx**

I build end-to-end analytics solutions — from raw data and SQL through to dashboards that answer a specific business question. I also test controls and models against their limits, including checking for data leakage and comparing results on a like-for-like basis. Based in Noida, India. Open to relocation, available to join immediately.

Currently a freelance Data Annotator at Innodata, checking AI-generated charts, dashboards and reports against their underlying data and annotating image, video, audio and text for AI training.

**Portfolio:** https://beingbrute.github.io

**LinkedIn:** https://www.linkedin.com/in/aditya-ranjan-data

**Tableau Public:** https://public.tableau.com/app/profile/aditya.ranjan7019

**Email:** adityaranjan17302215@gmail.com

**HackerRank:** certified in SQL (Advanced), Python (Basic) and R (Intermediate), with 5-star Gold badges in SQL and Python. https://www.hackerrank.com/profile/adityaranjann1

---

### Featured Projects

#### Sales, Margin & Plant Cost Analytics

`PostgreSQL` `Python` `Excel` `Power BI` `PowerPoint` `Local LLM` — https://github.com/beingbrute/Sales-Margin-Plant-Cost-Analytics

A COO-office analysis for a fictional consumer electricals maker on synthetic SAP-style data (156,494 cleaned billing lines, 3 plants, 4 warehouses). A price-volume-mix-cost-returns margin bridge that adds up exactly, plant cost against standard, supply chain losses, a billing-to-ledger reconciliation that gates the monthly review pack, an Excel business case with 248 live formulas, a 4-page Power BI report, an 8-slide leadership deck, and 34 pytest tests including an independent pandas recalculation.

**Key finding:** copper rose 18% from July to September while wire prices stayed flat, cutting wire gross margin from 20.1% to 8.0% until the October price increase (about ₹6.8 crore lost); a North water-heater shortfall cost ₹4.22 crore of margin plus ₹1.09 crore of extra freight.

**Recommendation:** add a copper price-review trigger, and overhaul the Haridwar line and pre-build only the remaining shortfall: ₹2.61 crore a year against ₹5.27 crore for doing nothing, with about a one-year payback.

#### Last-Mile Delivery Operations & Cost Analytics

`PostgreSQL` `Python` `Excel` `Power BI` `Google Sheets` `Apps Script` — https://github.com/beingbrute/Last-Mile-Delivery-Ops-Cost-Analytics

Delivery performance, unit cost, vendor billing audit and fleet decisions for a fictional rental company in Noida, Gurugram and Bengaluru (49,852 completed tasks, synthetic data). Month-on-month cost split into volume and rate effects, vendor checks A01–A05, an Excel cost model with 292 formulas, a weekly Google Sheets MIS refreshed by an Apps Script trigger, Power BI, and 38 pytest tests.

**Key finding:** February's on-time fall (74.7% in Noida) came from warehouse stock-outs, May's cost rise came from a vendor billing the month twice (₹4.65 lakh), and Gurugram hired its nine riders about four months before the volume needed them.

**Recommendation:** recover ₹5.98 lakh of overbilling and add a duplicate-invoice check, move to five own vans per city, and hire riders as volume arrives.

#### Enterprise Cost Allocation, Chargeback Controls & BI Reporting

`PostgreSQL` `PL/pgSQL` `Python` `Excel` `Power Query` `Power BI` — https://github.com/beingbrute/Enterprise-Cost-Allocation-Chargeback

A full year of month-end shared-cost chargeback for a fictional company (synthetic data): validation checks that block a pool and open an owned exception, exact allocation to 61 cost centres, balanced journals with reversals instead of edits, 491 reconciliation checks, month-close controls, an expense-policy review of 484 claims, an Excel control workpaper built with Power Query and PivotTables, a 5-page Power BI report, and 43 pytest tests.

**Key finding:** $7,625,228.08 charged back in full, to the cent, across 98 balanced journals; 490 of 491 reconciliation checks passed, the one failure being a planted file error that was blocked before posting.

**Recommendation:** set a deadline for corrections that arrive after close, and check hierarchy changes against the department list before they are submitted.

#### Payment Transaction Controls & Fraud Risk Analytics

`Databricks` `PySpark` `SQL` `Alteryx` `Python` `Power BI` `Tableau` `Excel` — https://github.com/beingbrute/payment-fraud-risk-analytics

6.36M PaySim transactions run through a Bronze/Silver/Gold Databricks pipeline, with row count, total amount and fraud count reconciled at every layer. Six data-quality checks, five rule-based fraud controls (two cross-checked exactly against an independent Alteryx rebuild), a leakage-aware model comparison, an hourly fraud-count forecast, and a 4-page Power BI dashboard plus a Tableau Public view.

**Key finding:** the random forest's 100% precision is a red flag, not a win. It's reading the same balance-draining pattern PaySim uses to simulate fraud. Measured fairly on the same test window, two simple rules (a receiver-balance check and a transfer-then-cash-out match) reach 100% and 98.65% precision but catch only about half of fraud, while logistic regression catches 97% at 52% precision, the more realistic estimate of what a model can do on this kind of data.

**Recommendation:** keep the two strongest rules as primary controls, retire or redesign the rule that flagged 2.49M transactions for 45 frauds, and use logistic regression to prioritize alerts.

#### FDA Drug Shortage Analysis

`PostgreSQL` `SQL` `Google Sheets` `Excel` `Python` `Local LLM` — https://github.com/beingbrute/FDA-Drug-Shortage-Analysis

The US FDA drug shortages list (1,605 records) analysed in Google Sheets, then loaded into a normalised PostgreSQL database with 23 data-quality checks, a read-only analyst role, indexing tests, a verified backup and restore, and a refresh where every change is logged by an audit trigger. Also tested how accurately a local LLM (Qwen3 4B) pulls recovery dates from free-text notes, and built an oncology brief with an Excel scoring model that adds FDA's NDC Directory.

**Key finding:** 69 drugs are in current shortage, with a median of 4.9 years on the list, and pediatric medicines are the most widely affected (17 of 69). The LLM matched the rules on 57 of 60 recovery dates; a format check caught two broken dates, but only comparing against a reference caught the date it missed.

**Recommendation (oncology brief):** shortlist streptozocin and pentostatin, which have no generic supplier, for a feasibility study, and re-run the screen monthly as the list changes.

#### Customer Revenue & Retention Analytics

`Python` `Snowflake` `Tableau` `local LLM` — https://github.com/beingbrute/Customer-Revenue-Retention-Analytics

1,033,036 retail transactions through a three-layer Snowflake warehouse (RAW, STAGING, ANALYTICS), with row counts and revenue totals reconciled across every layer. RFM segmentation, monthly cohort retention, and product classification using a locally hosted LLM.

**Key finding:** the Champions segment is 24.74% of identified customers but generates 74.04% of identified-customer net revenue.

**Recommendation:** weight retention effort toward Champions and test a follow-up within 30 days of the first order.

#### Loan Default Risk Analysis

`Power BI` `DAX` `Power Query` — https://github.com/beingbrute/Loan-Default-Risk-Analysis

A four-page risk report on a 255,347-loan portfolio covering borrower risk drivers, financial exposure and YTD/YoY time intelligence, built on a semantic model with a dedicated date table. Rebuilt after I found the first version's default rate divided each group's defaults by all loans, then checked every KPI against the source data.

**Key finding:** defaulted loans carry above-average balances — 13.15% of portfolio value against an 11.61% default rate.

**Recommendation:** size exposure by loan value, not only by count, and test tighter approval criteria for the highest-risk segments.

#### Inventory Demand & Supply Analysis

`SQL Server` `MySQL` `Power BI` `DAX` — https://github.com/beingbrute/Inventory-Demand-Supply-Analysis

Inventory fulfillment analysis on a practice dataset, including a data-quality fix and a SQL Server to MySQL reporting migration, both in a simulated production environment and revalidated after the source change.

**Key finding:** $97.37K in revenue at risk, ranked differently by shortage volume than by financial exposure.

**Recommendation:** set reorder points for the top 10 products by revenue at risk and track demand and value fulfillment together.

---

### Tech Stack

**Languages & Querying:** SQL (PostgreSQL, Snowflake, Databricks, SQL Server, MySQL), Python (Pandas, NumPy, scikit-learn, PySpark), DAX, Power Query

**BI & Visualization:** Power BI, Tableau (Tableau Public), Advanced Excel (PivotTables, Power Query, business cases with live formulas, control workpapers), Matplotlib, Seaborn

**Data Engineering:** ETL pipelines, data warehousing, medallion architecture (Bronze/Silver/Gold), Power BI semantic modeling, data validation and reconciliation, data-quality checks, pseudonymization (salted SHA-256 hashing of account IDs), cross-tool reconciliation (SQL vs Alteryx), database design (keys, CHECK constraints), role-based access, backup and restore, audit triggers

**Analytics:** RFM segmentation, cohort retention analysis, KPI development, time intelligence, ABC analysis, fraud control testing, predictive modeling, precision/recall and PR-AUC evaluation, model leakage detection, hourly time-series forecasting (seasonal naive baseline vs regression back-test), threshold trade-off analysis, stratified sample review, hypothesis testing (Fisher's exact test), weighted scoring models

**Automation:** Excel VBA, Google Apps Script, Power Automate Desktop, Windows Task Scheduler, pytest

**Tools:** Jupyter Notebook, Git, GitHub, GitHub Desktop, VS Code, Ollama, Alteryx Designer, Databricks, Google Sheets, Excel, PowerPoint

---

### How I work

**Start with the business question.** What decision does this need to support?

**Make the numbers trustworthy.** Validate, reconcile across layers, document assumptions.

**Challenge the result.** If a model looks too good, find out why before reporting it, and compare methods on the same data before drawing conclusions.

**Make the insight usable.** Clear dashboards, with the limits of the analysis stated plainly.

Every project above includes its code (SQL, Python or DAX), documentation, and the reasoning behind each decision. More projects, including CDD risk decisioning and business data-quality automation, are on the [portfolio](https://beingbrute.github.io) and in my repositories.
