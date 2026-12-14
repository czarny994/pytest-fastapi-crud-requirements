# Requirement: list users with pagination and search

## Requirement

`GET /api/users/` must return a list of users. The endpoint must support `limit` and `page` parameters (defaulting to `10` and `1`, respectively) and filter results by the first-name substring supplied in the `search` parameter.

## Coverage

- **Code: covered** — the `get_users()` endpoint in [app/user.py](../pytest-fastapi-crud-fork/app/user.py) implements the limit, pagination, and `first_name` filtering.
- **Tests: not covered** — [tests/test_crud_api.py](../pytest-fastapi-crud-tests/tests/test_crud_api.py) contains no test for listing users or for the `limit`, `page`, and `search` parameters.

