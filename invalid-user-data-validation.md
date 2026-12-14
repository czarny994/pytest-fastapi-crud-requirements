# Requirement: reject invalid user data

## Requirement

The API must reject invalid input in user creation and update requests with HTTP `422`.

## Coverage

- **Code: covered** — the fields and data types are defined by `UserBaseSchema` in [app/schemas.py](../pytest-fastapi-crud-fork/app/schemas.py), and FastAPI validates request bodies.
- **Tests: covered** — `test_create_user_wrong_payload` checks a creation request with required data missing, while `test_update_user_wrong_payload` checks an invalid `first_name` type. Both tests in [tests/test_crud_api.py](../pytest-fastapi-crud-tests/tests/test_crud_api.py) expect HTTP `422`.

