# Setup & Commands — BDDR-700

This file documents how to run the project locally (recommended) and how outputs are managed.

---

## Recommended environment
- OS: Windows / macOS / Linux
- Python: **3.10+**
- Run everything in a **virtual environment**
- Use an IDE (Cursor / VS Code) + git for version control

> Note: CadQuery depends on OpenCascade. Installing via pip works on many systems, but if pip fails, use Conda.

---

## Repo conventions
- `docs/01_parameters.yml` is the **single source of truth** for geometry and constraints.
- `cad/` contains Python generators.
- `out/` contains exported STEP/STL and is **gitignored**.
- `images/` holds screenshots/renders for evidence.

---

## Local setup (pip / venv)
### 1) Create venv
```bash
python -m venv .venv
