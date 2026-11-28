# Production Job Postings Pipeline (v2) - dbt + Databricks

[![dbt Docs](https://img.shields.io/badge/dbt_docs-live-blue)](https://ciachula.github.io/dbt-databricks-pipeline/)
![Databricks](https://img.shields.io/badge/warehouse-Databricks-FF3621)

![P2 pipeline architecture](img/p2_pipeline.png)

A production-grade **dbt pipeline on Databricks** that processes **843,097 raw job posting scrapes** and is rebuilt every night by a scheduled job, with **no secrets stored anywhere**.

- Models the data through **medallion layers into a tested star schema**: 491,140 jobs at a clearly declared grain
- Keeps a full year of **salary history with SCD2 snapshots**: 504,591 version rows
- Loads data **incrementally** and runs on its own as a **scheduled Databricks Job**, without any access tokens

> **v2 of this pipeline**: [v1](https://github.com/Ciachula/dbt-duckdb-pipeline) built the foundations on DuckDB + GitHub Actions. v2 moves the same dataset to a real cloud data warehouse and adds what production pipelines need: Databricks, SCD2 history, incremental loads, and a scheduled job.

| What I Built | How I Implemented | Where to Look |
| --- | --- | --- |
| **Star schema** | fact, dimension, and bridge tables on a declared grain | [`analytics/models/marts/`](analytics/models/marts/) |
| **SCD2 snapshots** | a year of salary history, backfilled in one query | [`analytics/snapshots/`](analytics/snapshots/) + [`scripts/`](scripts/) |
| **Incremental fact table** | merge on `job_id`, so only new days are loaded | [`fct_job_postings.sql`](analytics/models/marts/fct_job_postings.sql) |
| **Macros** | a custom salary parser + an overridden built-in macro | [`analytics/macros/`](analytics/macros/) |
| **Tests** | generic, singular, and custom generic tests | [`analytics/tests/`](analytics/tests/) + the properties YAMLs |
| **Environments** | `dev` and `prod` as separate catalogs: dev from the laptop, prod only from the scheduled job | Unity Catalog: `dev` + `prod` |
| **Orchestration** | scheduled Databricks Job with zero secrets | Databricks → Jobs & Pipelines |
| **Analyses** | business questions stored next to the models that answer them | [`analytics/analyses/`](analytics/analyses/) |

---

## ⚙️ The dbt Pipeline

Raw scrapes move through the medallion layers: **raw → staging → intermediate → star schema marts**. In parallel, snapshots capture the change history from the staging layer. The lineage graph below shows every model dbt builds:

![dbt lineage graph](img/lineage2.png)

Key dbt features used in the project:

| dbt Feature | How I Used It |
| --- | --- |
| Declared sources | `source('jobs', 'raw_job_postings')`, with no hardcoded paths |
| Jinja beyond templating | benefit flags generated in a loop, so adding a new flag takes one edit |
| Custom macro | `parse_salary()`: one expression, written once and reused in four places |
| Installed package | `dbt_utils.get_column_values()`: the roles loop reads values from the data instead of a hardcoded list |
| Overriding a built-in | `generate_schema_name`, so each model lands in the schema matching its folder |
| Seeds | the skill taxonomy as version-controlled reference data |
| Test-driven cleaning | a `not_null` test found 6,255 postings without an ID; they were removed deliberately and documented |
| Singular + custom tests | `assert_salaries_sane` caught 27 salaries typed with a `…–1M` ceiling that standard schema tests would miss |
| SCD2 snapshots | `check` strategy on 13 content columns, with `searched_at` dating each version |
| Incremental | merge on `job_id`, using `is_incremental()` and a `search_date` high-water mark filter |
| Environments | `dev` catalog from the local profile, `prod` catalog written only by the scheduled job |

`dbt build` compiles the SQL, materializes the models, runs the tests, and **fails the run if any test fails**. The same command is used locally and in the scheduled job.

---

## 🚀 Production

**Databricks** handles the whole runtime (storage, compute, and scheduling) on a single platform:

- **Dev and prod as catalogs:** builds from the laptop go to the `dev` catalog; only the scheduled job writes the same schemas to `prod`
- **Scheduled Databricks Job:** runs the full pipeline every night: `load_raw` (the ingestion notebook), then `dbt deps` → `dbt debug` → `dbt build`, pulling the code directly from GitHub
- **Zero secrets:** the job creates a temporary-credentials profile for the attached SQL warehouse and revokes it after the run, so there are no tokens in the repo and no CI secrets to manage

Any BI tool can connect directly to the warehouse: the Databricks SQL editor, Excel, Power BI, and Tableau can all query the `prod` catalog.

---

## 📸 Snapshots

The marts keep only the **latest** version of each job posting, while the snapshot table keeps **every version** (SCD2 tracking on 13 columns):

- **504,591** version rows across **491,140** jobs, including **10,187** jobs with a real change history
- **2,756** postings changed their salary between scrapes
- Analyses built on top: [`top_posting_editors.sql`](analytics/analyses/top_posting_editors.sql) (Meta edits its postings most often, 415 times) and [`salary_swings.sql`](analytics/analyses/salary_swings.sql) (one posting jumped from $60K to $1,000,000, showing how snapshots catch typos as they happen)

---

## 📖 Docs

Model structure, tests, and column descriptions were written as part of development, so the docs site simply presents work that was already done:

**→ [ciachula.github.io/dbt-databricks-pipeline](https://ciachula.github.io/dbt-databricks-pipeline/)**

The site includes:

- The full **lineage graph** (raw → staging → intermediate → star schema → snapshot)
- **Model and column descriptions** defined in YAML
- Which columns are covered by **tests**

The same descriptions are also stored in the warehouse: `persist_docs` pushes them to Unity Catalog, so they appear in Catalog Explorer right next to the data.

---

## 💻 Run it yourself

Prerequisites: a Databricks workspace (the [Free Edition](https://www.databricks.com/learn/free-edition) is enough) with the raw job postings data loaded into a `raw` catalog. Then:

```bash
uv sync && source .venv/bin/activate     # set up the environment
dbt deps                                 # install packages (dbt_utils); dbt_packages/ is not committed
dbt debug                                # test the connection (profiles.yml holds your own host/token)
dbt build                                # models + tests + seeds
dbt snapshot                             # one SCD2 run (runs nightly in production)
```

To backfill a year of snapshot history in one step, paste [`scripts/backfill_job_postings_snapshot.sql`](scripts/backfill_job_postings_snapshot.sql) into the Databricks SQL editor. After that, `dbt snapshot` continues from where the backfill ended.

---

## 📁 Project layout

```text
.
├── analytics/
│   ├── dbt_project.yml
│   ├── models/                       # staging → intermediate → marts (star schema)
│   ├── snapshots/                    # SCD2: job_postings_snapshot
│   ├── seeds/                        # skill taxonomy
│   ├── macros/                       # parse_salary + generate_schema_name
│   ├── tests/                        # singular + custom generic tests
│   └── analyses/                     # business questions
├── scripts/                          # load_raw.py (the job's ingestion task) + snapshot backfill
└── img/                              # README images
```

---

*Inspired by Luke Barousse's [dbt for Data Analytics & Engineering course](https://www.lukebarousse.com). Dataset: real job postings collected daily, July 2025 – June 2026.*
