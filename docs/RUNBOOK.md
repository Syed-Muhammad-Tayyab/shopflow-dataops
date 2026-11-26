<div align="center">

# ▶️ ShopFlow DataOps — Runbook

**Developed by Syed Muhammad Tayyab**

</div>

Run every step **in order**. All SQL scripts use `sqlcmd` with Windows authentication against `.\SQLEXPRESS`; adjust `-S` if your instance differs.

```powershell
$S = ".\SQLEXPRESS"
function Run-Sql($f) { sqlcmd -S $S -E -C -b -i $f; if ($LASTEXITCODE) { throw "Failed: $f" } }
```

## 0️⃣ Environment
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m pytest              # 41 passed expected
python -m src.test_sql_connection   # prints DB name + server
```

## 1️⃣ Source data
Download the Olist dataset and copy these four files to `data\raw\`:
`olist_customers_dataset.csv`, `olist_products_dataset.csv`, `olist_orders_dataset.csv`, `olist_order_items_dataset.csv`.

Optional exploration:
```powershell
python -m src.inspect_olist
python -m src.check_relationships
python -m src.check_data_quality
```

## 2️⃣ Transactional database (`dbo`)
```powershell
.\deploy.ps1                         # runs 01, 02, 03
Run-Sql sql\04_security_roles.sql
Run-Sql sql\05_validate_database.sql
```

## 3️⃣ ETL load — parents before children
```powershell
python -m src.load_customers
python -m src.load_products
python -m src.load_orders
python -m src.load_order_items
Run-Sql sql\06_validate_etl.sql      # row counts & integrity
```

| Table | Expected rows |
|---|--:|
| `dbo.customers` | 99,441 |
| `dbo.products` | 32,951 |
| `dbo.orders` | 99,441 |
| `dbo.order_items` | 112,650 |

## 4️⃣ Warehouse (`dw`)
```powershell
Get-ChildItem sql\warehouse\*.sql | Sort-Object Name | ForEach-Object { Run-Sql $_.FullName }
```
Order: `01_create_schema` → `02–06 create dims/fact` → `07–10 load dims` → `11_load_fact_sales`.
Expect **112,650** rows in `dw.fact_sales`.

## 5️⃣ Analytics views
```powershell
Get-ChildItem sql\warehouse\analytics\*.sql | Sort-Object Name | ForEach-Object { Run-Sql $_.FullName }
```
Creates indexes (`00_optimize_warehouse`) and the four `dw.vw_*` views.

## 6️⃣ Power BI
Open `powerbi\ShopFlow_Ecommerce_Analytics.pbix` → **Transform data → Data source settings** → point to your server / `ShopFlowDB` → **Refresh**.

## 🧯 Troubleshooting
| Symptom | Fix |
|---|---|
| `sqlcmd introuvable` | Install SQL Server command-line tools and add them to `PATH` |
| `Pilote ODBC SQL Server introuvable` | Install Microsoft ODBC Driver 17 or 18 for SQL Server |
| FK violation while loading | Load in the order of step 3 |
| Duplicate key on re-run | Truncate the target tables (children first) before reloading |
| `ModuleNotFoundError: src` | Run from the repo root with `python -m …` |
