## Show Manager
Packaged show manager with one SQLite database, a FastAPI API, and the original text menu sharing the same data. Seeding uses multithreading (I/O-bound JSON load) and multiprocessing (CPU-bound dummy data generation).

## Full workflow (from zero to running)
1) Install the package (works the same for PyPI/TestPyPI/local builds):
```bash
python -m pip install -e .
```
If you want to install directly from TestPyPI, see the project page at https://test.pypi.org/project/show-manager/ and install with:
```bash
pip install -i https://test.pypi.org/simple/ show-manager
```

2) Run the API server (uses the same SQLite DB):
- Using the provided entrypoint (recommended):
  ```bash
  show-manager-api
  ```
Open http://localhost:8000/docs for interactive API docs and quick testing (all endpoints listed).

3) Use the original text menu (also uses the same DB):

This is handy for manual testing or a CLI-only workflow.
You can also run the copy under `manual_menu`:
```bash
python -m manual_menu.main
```
Or use the packaged entrypoint:
```bash
show-manager-menu
```

## Using the FastAPI endpoints
- Shows: `POST /shows`, `GET /shows`, `GET/PATCH/DELETE /shows/{id}`
- Users: `POST /users`, `GET /users`, `GET/PATCH/DELETE /users/{id}`
- Watchlist: `POST /users/{user_id}/watchlist/{show_id}`, `GET /users/{user_id}/watchlist`
- Watched: `POST /users/{user_id}/watched/{show_id}?rating=9.0`
- Extras: `GET /users/{user_id}/stats`, `GET /users/{user_id}/recommendations`

Quick cURL example:
```bash
curl -X POST http://localhost:8000/shows -H "content-type: application/json" \
     -d '{"title": "Interstellar", "genre": "adventure", "duration": 169, "rating": 8.7}'
```

## Package layout (where to look)
- `src/show_manager/database.py` — SQLite engine/session and defaults.
- `src/show_manager/models.py` — ORM models for shows, users, watchlists, watched.
- `src/show_manager/service.py` — Python API with CRUD + recommendations/stats.
- `src/show_manager/api.py` — FastAPI app; entry script `show-manager-api`.
- `src/show_manager/initializer.py` — concurrent seeding CLI; entry script `show-manager-init`.
- `src/show_manager/classes.py` — compatibility layer used by `main.py` text menu.

## Build/install for distribution
```bash
python -m pip install --upgrade build
python -m build
python -m pip install dist/show_manager-0.1.0-py3-none-any.whl
```

## Concurrency notes
- Multiprocessing (CPU-bound): synthetic shows are generated with `ProcessPoolExecutor`.
- Multithreading (I/O-bound): extra shows are loaded via `_load_threaded_shows` using `ThreadPoolExecutor` (simulated I/O fetch).
- You can exercise both by running the initializer: `show-manager-init init-db --generated-shows N` (or `show-manager-init --generated-shows N`).
