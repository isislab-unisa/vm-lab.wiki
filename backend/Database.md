## Database Overview  
This project utilizes the following tools for database management:  
- [PostgreSQL](https://www.postgresql.org/) – The primary database system.  
- [psycopg2](https://pypi.org/project/psycopg2/) – A PostgreSQL adapter for Python.  
- [SQLAlchemy](https://www.sqlalchemy.org/) – An ORM (Object-Relational Mapping) library for managing and interacting with database tables in Python.  

---

## Database Connection  
To perform database queries, you must obtain a database session using the `get_db()` function from `backend/database.py`.

> [!NOTE]
> The `get_db()` function is a generator that yields a database session object. It should be used within a `with` statement to ensure proper resource management.  
>
> Most functions that executes a database query require that a database session object must be passed as an argument. 

```python
with get_db() as db:
    # Execute your database query here
```

---

## Querying the Database  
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