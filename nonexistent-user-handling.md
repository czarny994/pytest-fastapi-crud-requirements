# Requirement: handle a nonexistent user

## Requirement

An attempt to retrieve or update a user that does not exist must return HTTP `404` and an error message that identifies the requested user ID.

## Coverage

- **Code: covered** — the `get_user()` and `update_user()` endpoints in [app/user.py](../pytest-fastapi-crud-fork/app/user.py) return `404` when no record is found.
- **Tests: covered** — `test_get_user_not_found` and `test_update_user_doesnt_exist` in [tests/test_crud_api.py](../pytest-fastapi-crud-tests/tests/test_crud_api.py) check the status and error message.

