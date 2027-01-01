# Industry Upskilling Roadmap: Data Analyst to Analytics Engineer and Data Scientist

This plan takes a working or aspiring data analyst toward analytics engineering, with an optional next step into data science. It assumes **8–10 hours per week for 12 weeks**. If you already do some of this at work, use the exit checks to skip ahead.

- **P0 — Must do now:** skills expected in most data analyst jobs. Finish these before collecting more courses.
- **P1 — Next:** skills that move you into analytics engineering and make your work reliable for other people.
- **P2 — Later:** data science and larger-scale data tools. Start after you have published at least two solid projects.

## Where you are starting

| You already have | Use it for | What this roadmap adds |
| --- | --- | --- |
| [Excel 25-day tracker](excel_tracker.md), [production checklist](production_workbook_checklist.md) | Excel, Power Query, basic DAX and workbook quality | End-to-end BI case studies and executive reporting |
| [SQL tracker](https://github.com/yash9614/makan_m/blob/main/question_tracker.md) | Joins, aggregation, windows, retention and interview SQL | Timed solving, warehouse SQL, dimensional modelling and tested transformations |
| [pandas tracker](https://github.com/yash9614/makan_m/blob/main/pandas_tracker) | Cleaning, merging, reshaping and time series | Reproducible pipelines, experiments and communication |
| [ML tracker](https://github.com/yash9614/makan_m/blob/main/ml_tracker.md) | A later transition to machine learning | When to start modelling and how to present a baseline |

The external references below come mainly from [faizanxmulla's public repositories](https://github.com/faizanxmulla?tab=repositories). His strongest material for this path is the SQL portfolio, especially the [8 Week SQL Challenge solutions](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge), followed by complete BI write-ups such as [Fischer Morrow](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics). Use those as comparisons after attempting a problem yourself.

## Priorities and must-dos

| Priority | Skill | Must-do | You are done when |
| --- | --- | --- | --- |
| **P0** | SQL at interview level | Practise joins, aggregation, CTEs, windows, deduplication, date handling, funnels and cohorts. Explain the grain of every query. | You solve an unfamiliar Medium problem in 25–30 minutes while talking through edge cases, and most of your first attempts handle nulls and ties correctly. |
| **P0** | Excel and Power Query | Build a refreshable report from several raw files using tables, XLOOKUP, dynamic arrays, PivotTables and Power Query. | Another person can add a monthly file, click Refresh and get reconciled totals. |
| **P0** | pandas | Clean messy files, validate merges, aggregate, reshape and analyse time series in a rerunnable notebook or script. | Your script runs from top to bottom on fresh data and records row counts and rejected rows. |
| **P0** | Power BI or Tableau | Pick **one** BI tool (Power BI fits naturally with this repo's Power Query and DAX material). Learn star schemas, filter context, measures and dashboard layout. | You publish a one-page dashboard with defined KPIs, working filters and a written recommendation. |
| **P0** | Git and GitHub | Work on branches, write small commits, open pull requests and write a README with setup steps. Keep secrets and large raw data out of commits. | Every portfolio project has a readable history and can be reproduced from its README. |
| **P0** | Stakeholder communication | Turn a vague request into a metric definition, and write findings as answer → evidence → action → caveat. | A reader can understand your one-page summary without opening the notebook. |
| **P1** | Statistics and A/B testing | Learn distributions, sampling, confidence intervals, hypothesis tests, statistical power, sample-size checks and common experiment errors. | You write an experiment plan before looking at results and calculate both significance and practical impact. |
| **P1** | Cloud warehouse | Choose **BigQuery** or **Snowflake**. Practise loading data, partitioning, clustering, controlling query cost and scheduling a query. | You load raw data, query it with cost limits in mind and document what each table contains. |
| **P1** | dbt and analytics engineering | Build staging → intermediate → mart models; add unique, not-null and relationship tests; document models; learn incremental models and snapshots. | `dbt build` runs your models and tests, and a deliberately broken input causes a test to fail. |
| **P1** | Data quality and metric ownership | Maintain a metric dictionary, reconciliation checks and a short incident note when numbers change. | Two dashboards using the same KPI return the same value. |
| **P2** | Data science fundamentals | Build a baseline model with scikit-learn, use time-aware or grouped validation, prevent leakage and explain errors. | You can justify whether the model improves on a simple rule and what it costs when wrong. |
| **P2** | Orchestration and distributed data | Learn the basics of scheduled pipelines (for example Airflow or Dagster), and Spark only if your target jobs use them. | You have scheduled one pipeline with failure alerts, or can explain how it would be scheduled. |
| **P2** | AI-assisted analysis | Use an AI assistant to draft queries or code, then verify results against known totals. | You can point to checks that catch incorrect generated SQL. |

**Deprioritize:** collecting certificates without projects, learning several BI tools at once, memorising obscure SQL tricks, and starting deep learning before your SQL and experimentation skills are solid.

## Tools: what to practise in each

| Tool | Practice | Local and external material |
| --- | --- | --- |
| SQL | Three interview problems and one business case each week. Re-solve missed problems after a week without notes. | [SQL Level-Up](https://github.com/yash9614/makan_m/blob/main/question_tracker.md#5-level-up-sql-questions-industry--interview-step-up), [solved industry SQL patterns](https://github.com/yash9614/makan_m/blob/main/question_tracker.md#8-solved-industry-sql-patterns), [SQL concepts](https://github.com/yash9614/makan_m/blob/main/question_tracker.md#7-core-interlinked-industrial-concepts-sql--excel--analytics-delivery), [8 Week SQL Challenge](https://8weeksqlchallenge.com/) |
| Excel and Power Query | Monthly folder imports, data-quality queries, dynamic reports and DAX. | [Day 18](excel_tracker.md#day-18-power-query-append-merge-folder-imports-and-refresh), [Day 21](excel_tracker.md#day-21-power-pivot-the-data-model-and-basic-dax-plus-vba-and-python-awareness), [business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md) |
| pandas | Recreate one SQL analysis in pandas and reconcile the results. | [High-ROI pandas questions](https://github.com/yash9614/makan_m/blob/main/pandas_tracker#high-roi-must-do-questions), [solved pandas practice](https://github.com/yash9614/makan_m/blob/main/pandas_tracker#part-3-solved-industry-pandas-practice) |
| Power BI or Tableau | Star schema, calendar table, KPI cards, drill-down and accessible colour choices. | [Business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md), [hospital KPI project](https://github.com/faizanxmulla/Massachusetts-General-Hospital-Tailored-KPI-Analysis), [Microsoft Learn: Power BI](https://learn.microsoft.com/en-us/training/powerplatform/power-bi) |
| Git | Branch → commit → pull request → review → merge. Add a `README`, `requirements` file and `.gitignore`. | [Git documentation](https://git-scm.com/doc), [GitHub Skills](https://skills.github.com/) |
| Cloud warehouse | Load a CSV into BigQuery or Snowflake, compare bytes scanned before and after partitioning, and set a budget alert. | [BigQuery documentation](https://cloud.google.com/bigquery/docs), [Snowflake documentation](https://docs.snowflake.com/) |
| dbt | Sources, staging models, marts, tests, documentation and lineage. | [dbt documentation](https://docs.getdbt.com/docs/introduction), the Type 2 history exercise in the [solved SQL patterns](https://github.com/yash9614/makan_m/blob/main/question_tracker.md#sql-s22) |
| Statistics and A/B testing | Define a primary metric and guardrails, check assignment balance, compute confidence intervals and avoid stopping early. | [pandas statistics concepts](https://github.com/yash9614/makan_m/blob/main/pandas_tracker#high-yield-statistics-concepts-for-pandas), [A/B testing notebook](https://github.com/faizanxmulla/data-science-portfolio/blob/main/AB%20-%20Testing/AB%20-%20test.ipynb) |
| Communication | A one-page brief and a five-minute presentation for each project. | Fischer Morrow's structure: executive summary, findings, recommendations, stakeholder questions and caveats |

## 12-week plan

A typical week: two sessions of skill practice, two sessions on the project, and one short session to write up results or do interview practice.

| Week | Priority | Focus | Deliverable and exit check |
| --- | --- | --- | --- |
| 1 | P0 | **SQL foundations and Git.** Joins, aggregation, null handling and deduplication. Put a practice repo under Git. | [ ] 10 SQL problems solved; first pull request opened. Review [data grain and join fan-out](https://github.com/yash9614/makan_m/blob/main/question_tracker.md#7-core-interlinked-industrial-concepts-sql--excel--analytics-delivery). |
| 2 | P0 | **Advanced SQL.** Windows, running totals, top-N, gaps and islands, sessionization. | [ ] 10 more SQL problems, including at least four from Section 8; two timed problems explained aloud. |
| 3 | P0 | **Excel and Power Query.** Refresh the monthly orders pipeline and automated checks. | [ ] Complete steps 1–3 of the [retail case study](BUSINESS-ANALYTICS-CASE-STUDIES.md#case-study-1-why-did-orders-drop-in-december) and match its control totals. |
| 4 | P0 | **Power BI and stakeholder reporting.** Data Model, DAX measures, dashboard and one-page brief. | [ ] **Portfolio project 1** published, with a dashboard screenshot and a five-minute recorded or rehearsed explanation. |
| 5 | P0 | **pandas.** Cleaning, validated merges, reshaping and time series. | [ ] Reproduce the retail KPIs in pandas and reconcile them to Excel; solve 10 pandas exercises. |
| 6 | P1 | **Cloud warehouse.** Load raw sales or public data into BigQuery or Snowflake. Practise date filters, partitioning and cost estimates. | [ ] Raw tables loaded by a documented script or steps; notes on query cost and table grain. |
| 7 | P1 | **dbt basics.** Create staging and mart models, add tests and documentation. | [ ] `dbt build` passes; model diagram and metric dictionary committed. |
| 8 | P1 | **Product analytics SQL.** Cohorts, funnels, retention, churn and attribution. | [ ] **Portfolio project 2** completed: warehouse → dbt → dashboard. Compare your approach with the [Foodie Fi subscription case](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%233%20-%20Foodie%20Fi). |
| 9 | P1 | **Statistics and A/B testing.** Confidence intervals, power, sample ratio mismatch and multiple comparisons. | [ ] **Portfolio project 3**: an experiment analysis with a prewritten plan and a ship / don't-ship recommendation. |
| 10 | P1 | **End-to-end review.** Improve one project based on feedback from another person. Add a scheduled refresh or a documented manual refresh procedure. | [ ] Feedback incorporated through a pull request; all READMEs allow a fresh run. |
| 11 | P2 / interview | **Data science bridge.** Build a simple churn or demand baseline with leakage checks, using the [ML tracker](https://github.com/yash9614/makan_m/blob/main/ml_tracker.md). If targeting analytics engineering only, use this week for incremental dbt models and snapshots. | [ ] Baseline comparison or incremental model, plus limitations. |
| 12 | P0 / P1 | **Interview preparation.** Timed SQL, Excel or BI exercise, product case, behavioural stories and résumé updates. | [ ] Two mock interviews completed; three projects pinned on GitHub; résumé bullets quantify outcomes. |

Keep up three SQL problems per week throughout weeks 3–12, even when the main topic changes.

## Portfolio projects

Three finished projects are better than many unfinished notebooks. Build your own version and credit any dataset or tutorial you used.

### 1. Retail performance dashboard (P0)

- **Build:** combine raw monthly files with Power Query, create a star schema and publish an Excel or Power BI dashboard. Start with the [business analytics case studies](BUSINESS-ANALYTICS-CASE-STUDIES.md); extend them with a larger public or synthetic dataset.
- **Hiring managers look for:** clear KPI definitions, evidence of cleaning and reconciliation, a dashboard that answers a business question, and a recommendation tied to numbers.
- **Compare with:** [Fischer Morrow Market Analytics](https://github.com/faizanxmulla/Fischer-Morrow-Market-Analytics) and [Walmart sales analysis](https://github.com/faizanxmulla/sql-portfolio/tree/main/projects/walmart-sales-analysis).

### 2. Analytics engineering pipeline for customer retention (P1)

- **Build:** load orders and customer data into BigQuery or Snowflake, model staging tables and marts in dbt, add tests, and show cohort retention, conversion and monthly growth in a dashboard.
- **Hiring managers look for:** declared grain for each model, sensible naming, automated data tests, documentation, idempotent reruns and an explanation of cost or incremental processing.
- **Compare with:** the SQL portfolio's [subscription](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%233%20-%20Foodie%20Fi) and [funnel](https://github.com/faizanxmulla/sql-portfolio/tree/main/case-studies%20-%208%20week%20SQL%20challenge/%236%20-%20Clique%20Bait) case studies.

### 3. Experiment or product decision analysis (P1, bridge to P2)

- **Build:** plan and analyse an A/B test using public experiment data or a clearly labelled simulation. Check sample balance, estimate the effect with a confidence interval and examine guardrail metrics.
- **Hiring managers look for:** a hypothesis stated in advance, correct unit of analysis, distinction between statistical and practical significance, and an honest decision when the result is inconclusive.
- **Compare with:** the [A/B testing notebook](https://github.com/faizanxmulla/data-science-portfolio/blob/main/AB%20-%20Testing/AB%20-%20test.ipynb).

### README template for every project

1. The business question and a two-sentence answer.
2. Data source, license and grain.
3. Architecture or analysis steps, and how to reproduce them.
4. Dashboard image or key chart.
5. Findings, recommendation and limitations.
6. Data-quality checks performed.

## Communicating with stakeholders

Use this intake checklist when someone asks for analysis:
- What decision will this analysis change, and who makes it?
- Which metric defines success? Agree on numerator, denominator, time window and exclusions.
- When is the answer needed, and is a quick directional answer enough?
- Which existing report should the numbers match?

A short weekly update or final brief can follow this structure:

> **Recommendation:** what to do.  
> **Evidence:** the main metric, comparison and size of the change.  
> **Impact:** expected benefit, cost or risk.  
> **Confidence:** data limitations and what would change the conclusion.

Practise by rewriting one chart title as a conclusion, for example turning "December revenue by category" into a sentence that names the category responsible for the decline.

## Interview preparation

| Round | Prepare | Practice method |
| --- | --- | --- |
| SQL screening | Joins that duplicate rows, `WHERE` vs `HAVING`, `RANK` vs `DENSE_RANK` vs `ROW_NUMBER`, window frames, nulls, date boundaries | Solve aloud in 30 minutes; run your query on a tiny example with ties and missing values. |
| Excel / pandas practical | Cleaning a messy file, lookup or merge, pivot, reconciliation | Use [Day 25's timed case](excel_tracker.md#day-25-timed-excel-case-study-and-full-mock-interview) and one pandas exercise from each Part 3 group. |
| BI and modelling | Star vs snowflake schema, measures vs calculated columns, filter context, dashboard choices | Explain the model behind portfolio project 1 and why each visual is there. |
| Product and metrics case | "A key metric dropped. What do you do?" | Check data issues, define the metric, segment by time and user group, form hypotheses and propose a test. |
| Statistics and experiments | p-values, confidence intervals, selection bias, A/B test design | Explain portfolio project 3 to a non-specialist. |
| Analytics engineering | Dimensional modelling, slowly changing dimensions, dbt layers, testing, warehouse cost | Draw the lineage of portfolio project 2 from memory. |
| Behavioural | Disagreement, missed deadline, data error, influencing a decision | Prepare four short stories: situation, task, action, result. Include one time you corrected your own analysis. |

### Questions to answer from memory

**1. A stakeholder says your dashboard total doesn't match the finance report. What do you do?**

Compare definitions, filters, time zones, date boundaries and refresh times first. Then reconcile at the same grain, tracing differences down to transactions. Tell the stakeholder what you found and correct or document the difference.

**2. How would you investigate a sudden 20% drop in daily active users?**

Rule out tracking failures, delayed pipelines and definition changes. Check which platforms, regions, acquisition channels or app versions account for the drop, and compare with releases, holidays and marketing changes. Communicate the initial findings and follow up with the cause and recommended action.

**3. How do you decide whether an A/B test result should be shipped?**

Confirm that randomization and sample proportions look correct and that the planned sample size was reached. Compare the primary metric's effect and confidence interval with the minimum meaningful improvement, check guardrails, and consider cost and risk. Don't stop the test just because an early result looks significant.

**4. When should an Excel report become a warehouse and dbt model?**

When several people depend on it, manual refreshes cause errors, data volume becomes impractical, or the same metric must feed multiple reports. Keep Excel for exploration and small ad hoc analysis.

## Progress log

| Checkpoint | Date | Evidence |
| --- | --- | --- |
| P0 complete | | |
| P1 complete | | |
| Two mock interviews done | | |
| P2 project started | | |
