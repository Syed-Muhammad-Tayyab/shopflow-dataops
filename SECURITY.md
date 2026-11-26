<div align="center">

# 🔐 Security Policy

**Developed by Syed Muhammad Tayyab**

</div>

## ✅ Current safeguards
| Area | Practice |
|---|---|
| Credentials | Windows auth (`Trusted_Connection=yes`) — no passwords in code |
| Access | `shopflow_reader` / `shopflow_etl` roles in `sql/04_security_roles.sql` |
| Data | Raw CSVs and `.env` files are git-ignored |
| Integrity | Validation runs before any SQL connection; loads commit or roll back as a unit |
| Queries | Parameterised `executemany` inserts via `pyodbc` |

## ⚠️ Hardening ideas
- Move `SERVER` / `DATABASE` to environment variables.
- Run ETL under a dedicated login mapped only to `shopflow_etl`.
- Give Power BI a read-only login mapped to `shopflow_reader`.
- Keep the Jenkins container off the public internet; enable authentication and CSRF protection.
- Pin `pyodbc` to a specific version in `requirements.txt`.

## 📬 Reporting a vulnerability
Please **don't open a public issue**. Contact the maintainer privately via [GitHub](https://github.com/Syed-Muhammad-Tayyab) with reproduction steps.
