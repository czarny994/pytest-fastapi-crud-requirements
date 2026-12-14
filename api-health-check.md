# Requirement: API health check

## Requirement

`GET /api/healthchecker` must confirm that the API is available by returning HTTP `200` and the JSON response `{"message": "The API is LIVE!!"}`.

## Coverage

- **Code: covered** — the `root()` endpoint in [app/main.py](../pytest-fastapi-crud-fork/app/main.py).
- **Tests: covered** — `test_root` in [tests/test_crud_api.py](../pytest-fastapi-crud-tests/tests/test_crud_api.py) checks the status and exact response body.

