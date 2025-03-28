## Database Schema  
Below is a diagram of the main database tables and their relationships:  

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

## Table Descriptions
The models for the tables are in `backend/models`:
- **Base Model**: This is used by all the tables.
- **User**: Stores user-related information, including login credentials and roles.  
- **VirtualMachine**: Represents virtual machines owned by users, with encryption methods for secure handling of sensitive data like passwords and SSH keys.  
- **Bookmark**: Contains links saved by users, categorized by name and linked to user accounts.  