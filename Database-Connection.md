![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

## Overview 
Manages database sessions and **CRUD** operations via functions. These are in the file `backend/database.py`.

## Prerequisites
The database must be [configured](Local-Development-Setup#database-configuration) and working.

## Libraries  
This project utilizes the following tools for database management:  
- [psycopg2](https://pypi.org/project/psycopg2/): A PostgreSQL adapter for Python.  
- [SQLAlchemy](https://www.sqlalchemy.org/): An ORM (Object-Relational Mapping) library for managing and interacting with database tables in Python.  

## How does it work?

1. On the **server startup**, it reads database credentials (username, password, address, port, and name) from `.streamlit/secrets.toml` and constructs the database URL for a PostgreSQL database.
2. Sets up a SQLAlchemy engine and the session factory.
3. Loads initial users from `first_users.yaml` if the database is empty. It automatically hashes their passwords, and adds them to the database.


## API

### Database Connection
To perform database queries, you must first obtain a database session using the `get_db()` context manager function from `backend/database.py`.

> [!NOTE]
> The `get_db()` function is a **generator that yields a database session object**. It should be used within a `with` statement to ensure proper resource management.  
>
> Most functions that execute a database query require that a database session object must be passed as an argument. 

```python
with get_db() as db:
    # Execute your database query here
```

### Generic add and delete functions
This file provides two generic functions:
- `add_to_db()`: Adds a `User`, `VirtualMachine`, or `Bookmark` object to the database, commits the transaction, and refreshes the object.
- `delete_from_db()`: Removes a `User`, `VirtualMachine`, or `Bookmark` object from the database and commits the change.

```python
with get_db() as db:
    refreshed_VM = add_to_db(db, my_vm)
    
    delete_from_db(db, refreshed_VM)
```

<!-- 
### Querying the Database  
SQLAlchemy provides a powerful querying API, but remembering all query syntax can be cumbersome.  
To simplify common operations, each table class offers predefined helper methods such as `get_by_id()`, `find_all()`, and more.  

```python
with get_db() as db:
    # For example, get all the virtual machines of a certain user
    all_vms_of_user = VirtualMachine.find_by_user_name(db, "jsmith")

# Display them on the page
for vm in all_vms_of_user:
    st.write(vm)
```

-->