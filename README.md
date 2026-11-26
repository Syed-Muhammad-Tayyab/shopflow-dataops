<!-- ═══════════════════════════ HEADER ═══════════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:07152e,50:0d2d5e,100:14508f&height=130&section=header&text=Developed%20by%20Syed%20Muhammad%20Tayyab&fontSize=30&fontColor=ffffff&fontAlignY=38&animation=fadeIn" width="100%" alt="Developed by Syed Muhammad Tayyab"/>

<img src="docs/assets/banner.svg" width="100%" alt="ShopFlow DataOps banner"/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=700&size=24&duration=3200&pause=900&color=FFC83D&center=true&vCenter=true&width=780&height=50&lines=%F0%9F%9B%92+ShopFlow+DataOps+%E2%80%94+E-commerce+Data+Engineering;%F0%9F%90%8D+Python+%2B+Pandas+ETL+%E2%86%92+SQL+Server;%E2%AD%90+Star+Schema+Warehouse+%2B+SQL+Analytics;%F0%9F%A4%96+Jenkins+in+Docker+%2B+41+pytest+tests;%F0%9F%93%8A+Power+BI+Business+Dashboard" alt="Typing SVG"/></a>

<!-- badges row 1 : stack -->
<p>
<img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-3.1-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL%20Server-Express-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white"/>
<img src="https://img.shields.io/badge/pytest-41%20tests-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/Jenkins-CI-D24939?style=for-the-badge&logo=jenkins&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-Jenkins%20agent-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
</p>

<!-- badges row 2 : repo -->
<p>
<img src="https://img.shields.io/github/actions/workflow/status/Syed-Muhammad-Tayyab/shopflow-dataops/tests.yml?style=flat-square&label=tests&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/github/stars/Syed-Muhammad-Tayyab/shopflow-dataops?style=flat-square&color=ffc83d&logo=github"/>
<img src="https://img.shields.io/github/forks/Syed-Muhammad-Tayyab/shopflow-dataops?style=flat-square&color=3b82f6&logo=github"/>
<img src="https://img.shields.io/github/last-commit/Syed-Muhammad-Tayyab/shopflow-dataops?style=flat-square&color=22c55e"/>
<img src="https://img.shields.io/github/repo-size/Syed-Muhammad-Tayyab/shopflow-dataops?style=flat-square&color=a855f7"/>
<img src="https://img.shields.io/badge/reconciliation-BRL%200.00%20gap-22c55e?style=flat-square"/>
<img src="https://komarev.com/ghpvc/?username=Syed-Muhammad-Tayyab-shopflow&label=Views&color=14508f&style=flat-square"/>
</p>

<!-- nav -->
<p>
<a href="#-overview"><b>📖 Overview</b></a> •
<a href="#%EF%B8%8F-architecture"><b>🏗️ Architecture</b></a> •
<a href="#-data-warehouse"><b>⭐ Warehouse</b></a> •
<a href="#-power-bi-dashboard"><b>📊 Dashboard</b></a> •
<a href="#-getting-started"><b>🚀 Getting Started</b></a> •
<a href="#-testing--ci"><b>🧪 Tests & CI</b></a> •
<a href="#%EF%B8%8F-roadmap"><b>🗺️ Roadmap</b></a> •
<a href="#-developer"><b>👨‍💻 Developer</b></a>
</p>

</div>

<img src="docs/assets/divider.svg" width="100%"/>

<details>
<summary><b>📑 Table of Contents</b> (click to expand)</summary>

<br/>

1. [📖 Overview](#-overview)
2. [✨ Highlights](#-highlights)
3. [🏗️ Architecture](#%EF%B8%8F-architecture)
4. [📦 Dataset](#-dataset)
5. [🧹 Data Validation Rules](#-data-validation-rules)
6. [⭐ Data Warehouse](#-data-warehouse)
7. [📈 Business Analytics](#-business-analytics)
8. [📊 Power BI Dashboard](#-power-bi-dashboard)
9. [🧰 Tech Stack](#-tech-stack)
10. [📂 Project Structure](#-project-structure)
11. [🎨 Colour Palette](#-colour-palette)
12. [🚀 Getting Started](#-getting-started)
13. [🧪 Testing & CI](#-testing--ci)
14. [🔐 Security](#-security)
15. [🗺️ Roadmap](#%EF%B8%8F-roadmap)
16. [❓ FAQ](#-faq)
17. [🤝 Contributing](#-contributing)
18. [📜 License & Credits](#-license--credits)
19. [👨‍💻 Developer](#-developer)

</details>

<!-- ═══════════════════════════ OVERVIEW ═══════════════════════════ -->
## 📖 Overview

**ShopFlow DataOps** is an **end-to-end Data Engineering project** built on the **Olist Brazilian E-Commerce Public Dataset**. It takes raw CSV files all the way to a business dashboard:

> 📄 **CSV** → 🐍 **Python/Pandas validation** → 🗄️ **SQL Server (`dbo`)** → ⭐ **Star-schema warehouse (`dw`)** → 📈 **SQL views** → 📊 **Power BI**

…with automated **pytest** checks running in a **Dockerised Jenkins** pipeline, and agile delivery tracked through **Jira** tickets (`SCRUM-xx`) and GitHub Pull Requests.

<div align="center">

| 📄 Source rows | ⭐ Fact rows | 🧪 Tests | 📈 SQL views | 💰 Total revenue | ⚖️ Reconciliation gap |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **344,483** | **112,650** | **41 ✅** | **4** | **BRL 15.84M** | **BRL 0.00** |

</div>

<img src="docs/assets/pipeline.svg" width="100%" alt="Pipeline stages"/>

<!-- ═══════════════════════════ HIGHLIGHTS ═══════════════════════════ -->
## ✨ Highlights

<table>
<tr>
<th width="33%">🛠️ Engineering</th>
<th width="33%">⭐ Modelling</th>
<th width="33%">🤖 DataOps</th>
</tr>
<tr valign="top">
<td>

- 🐍 Modular Python loaders per entity
- 🧹 Centralised validation module
- 📦 Batched inserts (1,000 rows)
- ↩️ Commit / rollback on failure
- 🗓️ Strict datetime parsing
- 🔌 `pyodbc` with Windows auth

</td>
<td>

- 🗄️ Normalised `dbo` OLTP schema
- 🔑 PKs, FKs, indexes, roles
- ⭐ Star schema: 4 dims + 1 fact
- 🧮 Grain: one order item per row
- 💾 Persisted computed `total_amount`
- ⚡ Non-clustered indexes for BI

</td>
<td>

- 🧪 41 pytest tests (mocked SQL)
- 🐳 Jenkins LTS in Docker
- 🔁 Poll SCM on `main`
- 📋 JUnit test reporting
- ⚙️ GitHub Actions mirror (this repo)
- 🎫 Jira-driven branches & PRs

</td>
</tr>
</table>

<!-- ═══════════════════════════ ARCHITECTURE ═══════════════════════════ -->
## 🏗️ Architecture

<div align="center">
<img src="docs/images/architecture-overview.png" width="100%" alt="ShopFlow DataOps architecture overview"/>
<sub><i>Full architecture overview (labels in French).</i></sub>
</div>

<br/>

```mermaid
flowchart LR
    subgraph SRC["📄 Sources"]
        C1[customers.csv]
        C2[products.csv]
        C3[orders.csv]
        C4[order_items.csv]
    end
    subgraph ETL["🐍 Python ETL"]
        V["data_validation.py<br/>schema · nulls · dupes · dates"]
        L["load_*.py<br/>pyodbc · batch 1,000"]
        V --> L
    end
    subgraph OLTP["🗄️ SQL Server · dbo"]
        T1[(customers)]
        T2[(products)]
        T3[(orders)]
        T4[(order_items)]
    end
    subgraph DW["⭐ Warehouse · dw"]
        D1[dim_customer]
        D2[dim_product]
        D3[dim_date]
        D4[dim_order]
        F{{fact_sales}}
        D1 & D2 & D3 & D4 --> F
    end
    subgraph BI["📊 Analytics"]
        VW["vw_revenue_summary<br/>vw_monthly_sales<br/>vw_top_categories<br/>vw_sales_by_state"]
        PBI[Power BI]
        VW --> PBI
    end
    SRC --> V
    L --> OLTP
    OLTP -- "sql/warehouse/07–11" --> DW
    F --> VW
```

<details>
<summary><b>🔁 How a single load runs</b></summary>

```mermaid
sequenceDiagram
    autonumber
    participant CSV as 📄 CSV file
    participant P as 🐍 load_orders.py
    participant V as 🧹 data_validation
    participant DB as 🗄️ SQL Server
    CSV->>P: pandas.read_csv()
    P->>V: validate_orders(df)
    alt invalid
        V-->>P: ValueError ❌ (stop before any SQL)
    else valid
        V-->>P: OK ✅
        P->>P: parse dates, NaN → None
        P->>DB: connect (Trusted_Connection)
        loop every 1,000 rows
            P->>DB: executemany(INSERT …)
        end
        alt error
            P->>DB: ROLLBACK ↩️
        else success
            P->>DB: COMMIT ✅
        end
    end
```

</details>

<!-- ═══════════════════════════ DATASET ═══════════════════════════ -->
## 📦 Dataset

Source: **[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)** (Kaggle).

| Dataset | File | Records |
|---|---|--:|
| 👤 Customers | `olist_customers_dataset.csv` | **99,441** |
| 📦 Products | `olist_products_dataset.csv` | **32,951** |
| 🧾 Orders | `olist_orders_dataset.csv` | **99,441** |
| 🛒 Order Items | `olist_order_items_dataset.csv` | **112,650** |

> [!NOTE]
> Raw CSVs are **not committed** — download them and place them in `data/raw/` (see [data/README.md](data/README.md)).

📚 Deep-dive docs: [inventory](docs/olist-inventory.md) · [data dictionary](docs/olist-data-dictionary.md) · [relationships](docs/olist-relationships.md) · [data quality](docs/olist-data-quality.md) · [exploration summary](docs/olist-exploration-summary.md)

<!-- ═══════════════════════════ VALIDATION ═══════════════════════════ -->
## 🧹 Data Validation Rules

All rules live in [`src/data_validation.py`](src/data_validation.py) and run **before any SQL connection is opened**.

| Entity | Checks |
|---|---|
| 👤 **Customers** | exact column set · no nulls · unique `customer_id` · 5-digit zip prefix |
| 📦 **Products** | exact column set · `product_id` present, unique & valid length · category length · numeric, non-negative, integer, INT-range measures |
| 🧾 **Orders** | exact column set · required values · unique `order_id` · valid IDs · status length · valid & mandatory dates |
| 🛒 **Order Items** | exact column set · required values · valid IDs · numeric/positive `order_item_id` · unique composite key · valid shipping date |

<!-- ═══════════════════════════ WAREHOUSE ═══════════════════════════ -->
## ⭐ Data Warehouse

Schema **`dw`** in `ShopFlowDB` · grain: **one order item per row** · **112,650** fact records.

```mermaid
erDiagram
    DIM_CUSTOMER ||--o{ FACT_SALES : buys
    DIM_PRODUCT  ||--o{ FACT_SALES : sold
    DIM_DATE     ||--o{ FACT_SALES : on
    DIM_ORDER    ||--o{ FACT_SALES : in

    FACT_SALES {
        bigint sales_key PK
        int order_key FK
        int customer_key FK
        int product_key FK
        int date_key FK
        int order_item_id
        int quantity
        decimal unit_price
        decimal freight_value
        decimal total_amount "computed, persisted"
    }
    DIM_CUSTOMER {
        int customer_key PK
        varchar customer_id
        varchar customer_unique_id
        nvarchar customer_city
        char customer_state
    }
    DIM_PRODUCT {
        int product_key PK
        varchar product_id
        nvarchar product_category_name
        int product_weight_g
    }
    DIM_DATE {
        int date_key PK
        date full_date
        char year_month
        nvarchar day_name
        bit is_weekend
    }
    DIM_ORDER {
        int order_key PK
        varchar order_id
        varchar order_status
        datetime2 order_purchase_timestamp
        datetime2 order_delivered_customer_date
    }
```

### ⚖️ Reconciliation (source vs warehouse, all statuses)

| Measure | Amount |
|---|--:|
| 📦 Product amount | BRL 13,591,643.70 |
| 🚚 Freight amount | BRL 2,251,909.54 |
| 💰 Total amount | BRL 15,843,553.24 |
| ✅ **Difference** | **BRL 0.00** |

<!-- ═══════════════════════════ ANALYTICS ═══════════════════════════ -->
## 📈 Business Analytics

Four views in [`sql/warehouse/analytics/`](sql/warehouse/analytics) feed Power BI:

| View | Answers |
|---|---|
| `dw.vw_revenue_summary` | Revenue, order count, average basket |
| `dw.vw_monthly_sales` | Revenue trend by `year_month` |
| `dw.vw_top_categories` | Best-selling product categories |
| `dw.vw_sales_by_state` | Revenue by Brazilian state |

**Delivered orders only:**

| KPI | Result |
|---|--:|
| 🧾 Delivered orders | **96,478** |
| 🛒 Delivered order items | **110,197** |
| 📦 Product revenue | **BRL 13,221,498.11** |
| 🚚 Freight revenue | **BRL 2,198,275.64** |
| 💰 Total incl. freight | **BRL 15,419,773.75** |

<!-- ═══════════════════════════ DASHBOARD ═══════════════════════════ -->
## 📊 Power BI Dashboard

<div align="center">
<img src="docs/images/shopflow-powerbi-dashboard.png" width="100%" alt="ShopFlow Power BI dashboard"/>
</div>

<details open>
<summary><b>🔍 What's on the dashboard</b></summary>

| Visual | Detail |
|---|---|
| 💶 KPI cards | Product revenue (EUR) · Total revenue incl. freight (EUR) · Delivered orders · Average order value |
| 📈 Line chart | Monthly product-revenue evolution, 2016-09 → 2018-08 |
| 🏆 Bar chart | Top 10 product categories by revenue |
| 🗺️ Bar chart | Top 10 Brazilian states by revenue |
| 🎚️ Slicer | Year filter |

📁 Report file: [`powerbi/ShopFlow_Ecommerce_Analytics.pbix`](powerbi/ShopFlow_Ecommerce_Analytics.pbix)

> [!NOTE]
> EUR values use a fixed **demonstration** rate of **1 EUR = 5.9624 BRL** — not a historical transaction rate.

</details>

<!-- ═══════════════════════════ TECH STACK ═══════════════════════════ -->
## 🧰 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,docker,jenkins,git,github,githubactions,vscode,windows&theme=dark" alt="stack icons"/>

</div>

| Technology | Role |
|---|---|
| 🐍 **Python 3.11+** | ETL scripting |
| 🐼 **Pandas 3.1** | CSV reading, cleaning, transformations |
| 🔌 **pyodbc** | SQL Server connectivity |
| 🗄️ **Microsoft SQL Server (Express)** | OLTP storage + dimensional warehouse |
| 🧪 **pytest 9** | Validation, ETL and loader tests |
| 🐳 **Docker** | Jenkins execution environment |
| 🤖 **Jenkins LTS (JDK 21)** | Continuous Integration |
| ⚙️ **GitHub Actions** | Cloud CI mirror of the test stage |
| 📊 **Power BI Desktop** | Business Intelligence reporting |
| 🎫 **Jira** | Agile / Scrum tracking |

<!-- ═══════════════════════════ STRUCTURE ═══════════════════════════ -->
## 📂 Project Structure

```text
📦 shopflow-dataops
├── 📁 .github/
│   ├── 📁 ISSUE_TEMPLATE/              🐞 bug / ✨ feature templates
│   ├── 📁 workflows/tests.yml          ⚙️ GitHub Actions: pytest on every push
│   └── 📄 PULL_REQUEST_TEMPLATE.md
├── 📁 data/
│   ├── 📄 README.md                    where to put the Olist CSVs
│   └── 📁 raw/                         🚫 git-ignored source CSVs
├── 📁 docker/jenkins/Dockerfile        🐳 Jenkins LTS + Python + unixODBC
├── 📁 docs/
│   ├── 📁 assets/                      🎨 banner, divider, pipeline (SVG)
│   ├── 📁 images/                      🖼️ architecture + dashboard screenshots
│   ├── 📄 RUNBOOK.md                   ▶️ exact execution order
│   ├── 📄 git-workflow.md · jenkins-ci-automation.md
│   └── 📄 olist-*.md                   📚 dataset exploration & quality notes
├── 📁 powerbi/ShopFlow_Ecommerce_Analytics.pbix   📊
├── 📁 sql/
│   ├── 📄 01–04_*.sql                  🗄️ DB, tables, constraints, roles
│   ├── 📄 05–06_validate_*.sql         ✅ DB + ETL validation queries
│   ├── 📁 analytics/                   📈 OLTP analytics queries
│   └── 📁 warehouse/
│       ├── 📄 01–06_create_*.sql       ⭐ dw schema, dims, fact
│       ├── 📄 07–11_load_*.sql         🔄 dbo → dw loads
│       └── 📁 analytics/               📊 indexes + 4 BI views
├── 📁 src/
│   ├── 🧹 data_validation.py           central rules
│   ├── 📥 load_customers|products|orders|order_items.py
│   ├── 🔎 inspect_olist · explore_samples · analyze_schema
│   ├── 🔗 check_relationships · check_data_quality
│   └── 🔌 test_sql_connection.py
├── 📁 tests/                           🧪 7 files · 41 tests
├── 🤖 Jenkinsfile                      CI pipeline
├── ⚡ deploy.ps1                       one-shot SQL deployment (sqlcmd)
├── 📄 requirements.txt · pytest.ini
└── 📄 CONTRIBUTING · CODE_OF_CONDUCT · SECURITY · CHANGELOG · README
```

<!-- ═══════════════════════════ PALETTE ═══════════════════════════ -->
## 🎨 Colour Palette

| Swatch | Hex | Used for |
|:---:|:---:|---|
| ![](https://img.shields.io/badge/-%20%20%20%20%20%20-07152e?style=flat-square) | `#07152E` | Deep navy background |
| ![](https://img.shields.io/badge/-%20%20%20%20%20%20-14508f?style=flat-square) | `#14508F` | Gradient blue |
| ![](https://img.shields.io/badge/-%20%20%20%20%20%20-3b82f6?style=flat-square) | `#3B82F6` | Charts / Power BI series |
| ![](https://img.shields.io/badge/-%20%20%20%20%20%20-ffc83d?style=flat-square) | `#FFC83D` | Highlight gold (ShopFlow brand) |
| ![](https://img.shields.io/badge/-%20%20%20%20%20%20-22c55e?style=flat-square) | `#22C55E` | Success / reconciliation |
| ![](https://img.shields.io/badge/-%20%20%20%20%20%20-ef4444?style=flat-square) | `#EF4444` | SQL Server stage |
| ![](https://img.shields.io/badge/-%20%20%20%20%20%20-a855f7?style=flat-square) | `#A855F7` | Warehouse stage |

<!-- ═══════════════════════════ GETTING STARTED ═══════════════════════════ -->
## 🚀 Getting Started

### ✅ Prerequisites

| Tool | Version |
|---|---|
| 🐍 Python | 3.11+ |
| 🗄️ SQL Server | Express / Developer (instance `.\SQLEXPRESS`) |
| 🔌 ODBC Driver | Microsoft ODBC Driver 17 or 18 for SQL Server |
| 🧰 `sqlcmd` | for `deploy.ps1` |
| 📊 Power BI Desktop | to open the `.pbix` |
| 🐳 Docker Desktop | *(optional)* to run Jenkins |

### ⚡ Quick start (Windows / PowerShell)

```powershell
# 1️⃣ Clone
git clone https://github.com/Syed-Muhammad-Tayyab/shopflow-dataops.git
cd shopflow-dataops

# 2️⃣ Virtual env + dependencies
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# 3️⃣ Run the tests (no database or CSVs needed)
python -m pytest
```

### ▶️ Full pipeline

```powershell
# 4️⃣ Put the 4 Olist CSVs in data\raw\

# 5️⃣ Create database, tables and constraints
.\deploy.ps1

# 6️⃣ Load the transactional tables (order matters: parents first)
python -m src.load_customers
python -m src.load_products
python -m src.load_orders
python -m src.load_order_items

# 7️⃣ Build the warehouse — run sql\warehouse\01 → 11 in order, then sql\warehouse\analytics\00 → 04
```

📘 Step-by-step with every SQL script listed: **[docs/RUNBOOK.md](docs/RUNBOOK.md)**

> [!TIP]
> Not using `.\SQLEXPRESS`? Change the `SERVER=` value in the `src/load_*.py` scripts and `$server` in `deploy.ps1`.

<!-- ═══════════════════════════ TESTING ═══════════════════════════ -->
## 🧪 Testing & CI

```text
41 passed ✅
```

| Test file | Tests | Covers |
|---|:---:|---|
| `test_data_quality.py` | 6 | customer validation rules |
| `test_products_validation.py` | 7 | product rules |
| `test_orders_validation.py` | 7 | order rules + date parsing |
| `test_order_items_validation.py` | 7 | order-item rules + composite key |
| `test_etl_integration.py` | 3 | CSV → prepared rows |
| `test_sql_loader_mocks.py` | 8 | rollback & guard paths (mocked `pyodbc`) |
| `test_sql_loader_success.py` | 3 | commit paths (mocked `pyodbc`) |

<details>
<summary><b>🤖 Jenkins pipeline (Docker)</b></summary>

```mermaid
flowchart LR
    A["🔁 Poll SCM<br/>H/5 * * * *"] --> B["🔍 Check Environment"]
    B --> C["🐍 Create venv"]
    C --> D["📦 pip install"]
    D --> E["🧪 pytest → JUnit XML"]
    E --> F{"Result"}
    F -- pass --> G["✅ BUILD SUCCESS"]
    F -- fail --> H["❌ BUILD FAILED"]
```

```bash
docker build -t shopflow-jenkins docker/jenkins
docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home --name shopflow-jenkins shopflow-jenkins
# → http://localhost:8080 · create a Pipeline job pointing at this repo's Jenkinsfile
```

Details: [docs/jenkins-ci-automation.md](docs/jenkins-ci-automation.md)

</details>

<details>
<summary><b>⚙️ GitHub Actions</b></summary>

[`tests.yml`](.github/workflows/tests.yml) runs the same pytest suite on every push and PR (Ubuntu · Python 3.13 · unixODBC), so the badge at the top stays green without a local Jenkins server.

</details>

<!-- ═══════════════════════════ SECURITY ═══════════════════════════ -->
## 🔐 Security

- 🔑 **No passwords in code** — connections use Windows authentication (`Trusted_Connection=yes`).
- 👥 **Least privilege** — [`sql/04_security_roles.sql`](sql/04_security_roles.sql) creates the `shopflow_reader` and `shopflow_etl` database roles.
- 🚫 `.env` files and raw data are git-ignored.
- 📄 See **[SECURITY.md](SECURITY.md)** for reporting and hardening tips.

<!-- ═══════════════════════════ ROADMAP ═══════════════════════════ -->
## 🗺️ Roadmap

- [x] Olist exploration, inventory & data dictionary
- [x] Validation module + per-entity loaders
- [x] OLTP schema with constraints, indexes & roles
- [x] Star-schema warehouse + reconciliation
- [x] 4 analytical views + Power BI dashboard
- [x] 41 pytest tests + Jenkins in Docker
- [x] Repo redesign: docs, runbook, GitHub Actions, templates
- [ ] ⚙️ Connection settings from environment variables
- [ ] 🧩 Single orchestrator (`python -m src.pipeline`)
- [ ] 🐳 Docker Compose with SQL Server for integration tests
- [ ] 🌀 Incremental loads / SCD Type 2 on `dim_customer`
- [ ] 🌊 Airflow or Prefect scheduling
- [ ] 📊 Data-quality report published per run

<!-- ═══════════════════════════ FAQ ═══════════════════════════ -->
## ❓ FAQ

<details>
<summary><b>Do I need SQL Server to run the tests?</b></summary>

No. All 41 tests use small in-memory DataFrames and mock `pyodbc`, so `python -m pytest` works on any machine with Python and the requirements installed (on Linux, also install `unixodbc`).

</details>

<details>
<summary><b><code>ImportError: libodbc.so.2</code> on Linux / Docker</b></summary>

Install unixODBC: `sudo apt-get install unixodbc`. The Jenkins `Dockerfile` already does this.

</details>

<details>
<summary><b><code>Data source name not found</code> / driver errors</b></summary>

Install **Microsoft ODBC Driver 17 or 18 for SQL Server**. The loaders use Driver 18 if installed, otherwise Driver 17.

</details>

<details>
<summary><b>Why are revenue figures different in the README and the dashboard?</b></summary>

The README shows **BRL**; the dashboard shows **EUR** at the demo rate 1 EUR = 5.9624 BRL. Reconciliation figures include **all** order statuses, while KPIs use **delivered** orders only.

</details>

<details>
<summary><b>Why are some comments and docs in French?</b></summary>

The original project was written in French. Code, SQL and docs are kept as-is so the Jira history (`SCRUM-xx`) still matches; the README and repo tooling are in English.

</details>

<!-- ═══════════════════════════ CONTRIBUTING ═══════════════════════════ -->
## 🤝 Contributing

Please read **[CONTRIBUTING.md](CONTRIBUTING.md)**, the **[Code of Conduct](CODE_OF_CONDUCT.md)** and the **[Git workflow](docs/git-workflow.md)**.

```bash
git checkout -b feature/SCRUM-XX-short-description
python -m pytest                       # must stay green
git commit -m "feat: describe change (SCRUM-XX)"
git push origin feature/SCRUM-XX-short-description   # → open a PR to main
```

<!-- ═══════════════════════════ LICENSE ═══════════════════════════ -->
## 📜 License & Credits

- 🧑‍💻 **Original project:** ShopFlow DataOps by [@datasifaw](https://github.com/datasifaw).
- 🎨 **Repository redesign, documentation, GitHub Actions & tooling:** [Syed Muhammad Tayyab](https://github.com/Syed-Muhammad-Tayyab).
- 📦 **Dataset:** [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — check its Kaggle page for licence terms before reuse.
- 📄 The upstream project does not declare a code license; add a `LICENSE` only if you own the code or have permission.
- 🙏 Thanks to capsule-render, readme-typing-svg, shields.io and skillicons.dev.

<!-- ═══════════════════════════ DEVELOPER ═══════════════════════════ -->
## 👨‍💻 Developer

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=700&size=22&duration=3000&pause=800&color=FFC83D&center=true&vCenter=true&width=600&lines=Syed+Muhammad+Tayyab;BSCS+%E2%80%A2+Information+Security;Full-Stack+%26+Data+Enthusiast" alt="Syed Muhammad Tayyab"/>

<a href="https://github.com/Syed-Muhammad-Tayyab"><img src="https://img.shields.io/badge/GitHub-Syed--Muhammad--Tayyab-181717?style=for-the-badge&logo=github"/></a>
<img src="https://img.shields.io/badge/Based%20in-Islamabad%2C%20PK-01411C?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Focus-Full--Stack%20%2B%20Data%20%2B%20Security-14508F?style=for-the-badge"/>

<br/><br/>

**⭐ If this project helped you, drop a star — it keeps the repo alive!**

</div>

<!-- ═══════════════════════════ FOOTER ═══════════════════════════ -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14508f,50:0d2d5e,100:07152e&height=120&section=footer&text=Developed%20by%20Syed%20Muhammad%20Tayyab&fontSize=22&fontColor=ffffff&fontAlignY=72&animation=fadeIn" width="100%" alt="footer"/>
