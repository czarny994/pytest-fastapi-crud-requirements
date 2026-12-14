# Requirement: user creation

## Requirement

`POST /api/users/` must create a user from the submitted data and return HTTP `201`. The created user must subsequently be retrievable by its ID.

## Coverage

- **Code: covered** — the `create_user()` endpoint in [app/user.py](../pytest-fastapi-crud-fork/app/user.py) persists the user and returns a `UserResponse`.
- **Tests: covered** — `test_create_get_user` in [tests/test_crud_api.py](../pytest-fastapi-crud-tests/tests/test_crud_api.py) checks the `201` status, then retrieves the created user and verifies its data.

