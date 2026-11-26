# 📝 Changelog

*Developed by Syed Muhammad Tayyab*

## [2.0.0] — 2026-11-26 · Repository redesign
### ✨ Added
- Fully decorated `README.md` (animated banner, pipeline graphic, Mermaid architecture, star-schema ERD, CI diagrams, KPIs, FAQ, roadmap)
- `docs/RUNBOOK.md` with the exact execution order of every script
- `data/README.md` describing the required Olist CSVs
- GitHub Actions workflow running the 41 pytest tests on every push/PR
- Issue & PR templates, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `.editorconfig`
- SVG assets: banner, divider, pipeline

### 🔧 Changed
- `docs/images/Architecture_Générale.png` → `docs/images/architecture-overview.png` (ASCII name — the accented filename broke when the repo was zipped)
- `pytest.ini`: added `pythonpath = .` so plain `pytest` works as well as `python -m pytest`
- `.gitignore`: added `test-results/`, `.idea/`, `.DS_Store`

## [1.0.0] — Original release
- ShopFlow DataOps by @datasifaw — Olist ETL, SQL Server OLTP + warehouse, analytics views, Power BI, Jenkins CI, 41 tests
