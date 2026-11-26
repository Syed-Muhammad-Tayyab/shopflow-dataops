<div align="center">

# 🤝 Contributing to ShopFlow DataOps

**Developed by Syed Muhammad Tayyab**

</div>

## 🧭 Workflow
Follows [docs/git-workflow.md](docs/git-workflow.md):

1. Pick (or create) a Jira ticket `SCRUM-XX`.
2. Branch from `main`: `feature/SCRUM-XX-description` or `fix/SCRUM-XX-description`.
3. Develop and run `python -m pytest`.
4. Commit with a Conventional Commit + ticket: `feat: add dim_seller (SCRUM-60)`.
5. Push and open a PR to `main`; CI must be green.

## ✍️ Commit prefixes
`feat` · `fix` · `docs` · `test` · `chore` · `ci`

## 🐍 Python
- Put every new rule in `src/data_validation.py` and cover it in `tests/`.
- Keep `prepare_*_rows()` free of database access so it stays unit-testable.
- Mock `pyodbc` in tests — CI has no SQL Server.

## 🗄️ SQL
- Number new scripts to keep execution order obvious.
- Make scripts re-runnable (`IF OBJECT_ID … IS NULL`, `CREATE OR ALTER VIEW`).
- Update [docs/RUNBOOK.md](docs/RUNBOOK.md) when you add a step.

## 🚫 Never commit
Raw CSVs, `.env` files, credentials, or local `.pbix` exports with private data.
