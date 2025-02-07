
## Database Initialization
These scripts must be executed in the psql command line (or pycharm query console) to initialize the database with the tables.

### Create the Database

```sql
CREATE DATABASE "vm-lab"
    WITH
    OWNER = postgres -- or another user
    ENCODING = 'UTF8'
    LOCALE_PROVIDER = 'libc'
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
```

### Create the tables

> [!TIP] 
> **Future Developement**
>
> Make these scripts automatic when starting up the application.

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(128) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    role VARCHAR(10) NOT NULL
);
```

```sql
CREATE TABLE virtual_machines (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    host VARCHAR(50) NOT NULL,
    port INTEGER NOT NULL,
    username VARCHAR(50) NOT NULL,
    ssh_key BYTEA,
    password VARCHAR(128),
    shared BOOLEAN NOT NULL DEFAULT true,
    user_id INTEGER NOT NULL, 
    CONSTRAINT fk_user FOREIGN KEY (user_id)
        REFERENCES users(id) ON DELETE CASCADE 
);
```

```sql
CREATE TABLE bookmarks (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    link VARCHAR(255) NOT NULL,
    user_id INTEGER NOT NULL, 
    CONSTRAINT fk_user FOREIGN KEY (user_id)
        REFERENCES users(id) ON DELETE CASCADE 
);
```

## Streamlit
### Install pip Requirements
1. Clone this repository
2. Enable the venv
3. `pip install -r requirements.txt`


### Secrets
The file `.streamlit/secrets.toml` is used in the project as a way to keep important **configuration variables**, like: 
- database credentials
- modules URLs and formats
- other settings

> [!CAUTION]
> **It is mandatory to create and edit this file**. 
>
> It is included in the `.gitignore` file because it contains sensitive informations.

Usage Example:
```toml
################################
#     DATABASE CONNECTION      #
################################
db_username = "username"
db_password = "password"
db_address = "localhost" # or "127.0.0.1" or ip
db_name = "vm-lab"

################################
#     AUTHORIZATION COOKIE     #
################################
cookie_name = "cookie name"
cookie_key = "key"
cookie_expiry_days = 30

################################
#    SENSITIVE DATA CIPHER     #
################################
cipher_key = "some Fernet compliant key"

################################
#       SUPPORT MODULES        #
################################

#### Details of the modules
# SSH
ssh_module_url = "http://localhost"
ssh_module_port = "8888"

# SFTP
sftp_module_url = "http://localhost"
sftp_module_port = "8261"

#### FIRST REQUEST (CREDENTIALS) FORMAT
# Describes the URL of the first request to send credentials
# Use these variables:
# $SSH_URL -> The ssh module URL
# $SFTP_URL -> The sftp module URL
# $SSH_PORT -> The ssh module port
# $SFTP_PORT -> The sftp module port

ssh_credentials_request_format = "$SSH_URL:$SSH_PORT/create-credentials"
sftp_credentials_request_format = "$SFTP_URL:$SFTP_PORT/api/sftp/credentials/create"

#### SECOND REQUEST (CONNECTION) FORMAT
# Describes the URL of the second request to connect
# Use these variables:
# $SSH_URL -> The ssh module URL
# $SFTP_URL -> The sftp module URL
# $SSH_PORT -> The ssh module port
# $SFTP_PORT -> The sftp module port
# $CONNECTION_ID -> The ID obtained from the first request

ssh_connection_request_format = "$SSH_URL:$SSH_PORT/?connection=$CONNECTION_ID"
sftp_connection_request_format = "$SFTP_URL:$SFTP_PORT/?connection=$CONNECTION_ID"

######################################
#       VM SHARING PERMISSIONS       #
######################################
# This represents the minimum level of authority required to access other users' VMs:
# manager -> Admins and Managers can access these VMs 
# admin -> Only Admins can access these VMs
# disabled -> No one can access these VMs

vm_sharing_minimum_permissions = "manager"
```

You can generate the Fernet key in the python console:
```python
>> from cryptography.fernet import Fernet 
>> Fernet.generate_key()
```

### Run the application
You can use this command to run the application:
```shell
streamlit run app.py
```

Or, if you're using PyCharm, you can use the `Streamlit Run App` run configuration included in the project.

>[!IMPORTANT]
>Remember to also start the SSH and SFTP Modules.
>They do not stop the running of the main project, but you cannot access the vms with the terminal and file explorer.


