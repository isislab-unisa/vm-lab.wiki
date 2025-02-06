TODO: Improve wording
## Database
Regarding the database, this project uses:
- [PostgreSQL](https://www.postgresql.org/) as the database 
- [psycopg2](https://pypi.org/project/psycopg2/) as a database adapter in Python
- [SQLAlchemy](https://www.sqlalchemy.org/) to manage the database tables in Python

## Connection
To make database queries, you need to obtain the database session with the `get_db()` function from `backend/database.py`.

>[!TIP]
>The `get_db()` function is a generator function that yields the database session object, so it must be used alongside a `with` statement.
>```python
>with get_db() as db:
>    # A database query
>```

## Queries
You can use SQLAlchemy queries, but they're not simple to remember each time, so there are "shortcuts" in each table object, such as `get_by_id()`.

## Database Tables

```mermaid
classDiagram
    class User {
        + Integer id
        + String username
        + String email
        + String password
        + String role
        + String first_name
        + String last_name
        + hash_password(plain_password: str) str
        + verify_password(plain_password: str) bool
        + find_all() list[User]
        + find_by_id(user_id: int) User | None
        + find_by_user_name(user_name: str) User | None
        + find_by_email(email: str) User | None
        + find_by_role(role: Role) list[User]
        + to_credentials_dict() dict
    }
    style User fill:#2a5d3399


    class VirtualMachine {
        + Integer id
        + String name
        + String host
        + Integer port
        + String username
        + String password
        + LargeBinary ssh_key
        + Boolean shared
        + encrypt_key(key: bytes)
        + decrypt_key()
        + encrypt_password(password: str)
        + decrypt_password()
        + find_all() list[VirtualMachine]
        + find_by_id(vm_id: int) VirtualMachine | None
        + find_by_user_id(user_id: int) list[VirtualMachine]
        + find_by_user_name(user_name: str) list[VirtualMachine]
    }
    style VirtualMachine fill:#21385b99

    class Bookmark {
        + Integer id
        + String name
        + String link
        + find_all() list[Bookmark]
        + find_by_id(bookmark_id: int) Bookmark | None
        + find_by_user_id(user_id: int) list[Bookmark]
        + find_by_user_name(user_name: str) list[Bookmark]
    }
    style Bookmark fill:#5f3c2599

    User "1" --> "0..*" VirtualMachine : owns
    User "1" --> "0..*" Bookmark : owns
```