# Requirement: delete a user

## Requirement

`DELETE /api/users/{userId}` must delete the user and return HTTP `202`, operation status `Success`, and the message `User deleted successfully`. After deletion, the user must no longer be retrievable by ID.

## Coverage

- **Code: covered** — the `delete_user()` endpoint in [app/user.py](../pytest-fastapi-crud-fork/app/user.py) deletes the record and returns a confirmation message.
- **Tests: covered** — `test_create_delete_user` in [tests/test_crud_api.py](../pytest-fastapi-crud-tests/tests/test_crud_api.py) checks the deletion response, then verifies that retrieving the deleted user returns `404`.

