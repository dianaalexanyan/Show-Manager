![Show manager: a REST API and text menu for what to watch next](docs/banner.png)

# Show manager

[![tests](https://img.shields.io/github/actions/workflow/status/dianaalexanyan/show-manager/tests.yml?style=flat-square&label=tests)](https://github.com/dianaalexanyan/show-manager/actions/workflows/tests.yml) ![Python](https://img.shields.io/badge/Python-a33a08?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-a33a08?style=flat-square&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-a33a08?style=flat-square&logo=sqlalchemy&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-a33a08?style=flat-square&logo=sqlite&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-a33a08?style=flat-square&logo=pytest&logoColor=white)

A REST API and a text menu for keeping track of shows: what to watch, what you have watched and how you rated it. It also suggests shows from the genres you watch.

Built with Python, FastAPI, SQLAlchemy and SQLite.

## Run it

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[dev]"

show-manager-init                # optional: fill the database with sample shows
show-manager-api                 # http://127.0.0.1:8000/docs
```

Prefer the terminal? `show-manager-menu` opens a text menu that uses the same database.

Data is saved in `data/show_manager.db`. Set `SHOW_MANAGER_DB_DIR` to use another folder.

## API

Open `/docs` to see every endpoint and try it in the browser.

![The interactive API page](docs/api.png)

| What | Endpoints |
|---|---|
| Shows | `GET, POST /shows` and `GET, PATCH, DELETE /shows/{id}` |
| Users | `GET, POST /users` and `GET, PATCH, DELETE /users/{id}` |
| Watchlist | `GET /users/{id}/watchlist`, `POST /users/{id}/watchlist/{show_id}` |
| Watched | `GET /users/{id}/watched`, `POST /users/{id}/watched/{show_id}?rating=9` |
| Suggestions and stats | `GET /users/{id}/recommendations`, `GET /users/{id}/stats` |

```bash
curl -X POST http://127.0.0.1:8000/shows -H "content-type: application/json" \
  -d '{"title": "Interstellar", "genre": "adventure", "duration": 169, "rating": 8.7}'
```

## Code

| File | Job |
|---|---|
| `api.py` | HTTP endpoints |
| `service.py` | Rules and database queries, shared by the API and the menu |
| `models.py`, `schemas.py` | Database tables, and checks on incoming data |
| `initializer.py` | Sample data, made with threads and processes |

Run the tests with `pytest`.

There is no sign-in, so run it on your own computer only.
