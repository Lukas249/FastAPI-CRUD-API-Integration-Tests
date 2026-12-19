# FastAPI CRUD API Integration Tests

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![pytest](https://img.shields.io/badge/Tests-pytest-0A9EDC?logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](.github/workflows/ci-actions.yml)

REST CRUD API for **movies**, **ratings**, **tags**, and **links** backed by SQLite and CSV seed data, verified with `pytest` integration tests and GitHub Actions CI.

## Architecture & Flow

```text
                ┌──────────────────────────┐
                │      API (main.py)       │
                └────┬───────┬──────┬──────┘
                     │       │      │
       ┌─────────────┼───────┼──────┼─────────────┐
       ▼             ▼       ▼      ▼             ▼
  movies_api.py  ratings_api.py  tags_api.py  links_api.py
       └─────────────┴───────┴──────┴─────────────┘
                              │
                   schemas.py + tables_db.py
                              │
                              ▼
                     session_db.py ──► database/sqlite.db
                                        (seeded from *.csv)
