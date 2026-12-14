# Requirement: update a user

## Requirement

`PATCH /api/users/{userId}` must update an existing user's data and return HTTP `202` with operation status `Success`. The response must contain the updated data, and `updatedAt` must be later than `createdAt`.

## Coverage

- **Code: covered** — the `update_user()` endpoint in [app/user.py](../pytest-fastapi-crud-fork/app/user.py) updates the record and returns the updated data.
- **Tests: covered** — `test_create_update_user` in [tests/test_crud_api.py](../pytest-fastapi-crud-tests/tests/test_crud_api.py) checks the statuses, updated fields, and timestamp ordering.

