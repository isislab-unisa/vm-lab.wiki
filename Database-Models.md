Defines SQLAlchemy models for entities like `backend.models.User`, `backend.models.VirtualMachine`, and `backend.models.Bookmark`. Implements the main business logic for user, virtual machine, and bookmark management.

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
        + Boolean disabled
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
        + Integer user_id
        + String assigned_to
    }
    style VirtualMachine fill:#21385b99

    class Bookmark {
        + Integer id
        + String name
        + String link
        + Integer user_id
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