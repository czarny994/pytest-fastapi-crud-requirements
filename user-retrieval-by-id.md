# Requirement: retrieve a user by ID

## Requirement

`GET /api/users/{userId}` must return the user with the specified ID with HTTP `200` and operation status `Success`.

## Coverage

- **Code: covered** — the `get_user()` endpoint in [app/user.py](../pytest-fastapi-crud-fork/app/user.py) looks up a user by ID.
- **Tests: covered** — `test_create_get_user` in [tests/test_crud_api.py](../pytest-fastapi-crud-tests/tests/test_crud_api.py) checks the HTTP status, operation status, and returned user data.

