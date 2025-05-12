![Development Badge](https://img.shields.io/badge/Development-blue?style=for-the-badge&logo=htmx&logoColor=white&labelColor=black)

## Overview
A guide to setting up and using VM Lab in a **local** environment.

> [!NOTE]
> Approach recommended for the **developement environment**.

## IDE Compatibility
VM-Lab development works with popular Python IDEs:
- [Visual Studio Code](https://code.visualstudio.com/)
- [PyCharm](https://www.jetbrains.com/pycharm/)


## Prerequisites
Ensure you have the following installed on your machine:
- [PostgreSQL](https://www.postgresql.org/)
- [Python 3.12.9](https://www.python.org/downloads/release/python-3129/)

Also, ensure that the two modules are active before building the main app:
- [SSH Module](https://github.com/isislab-unisa/alfresco-ssh)
- [SFTP Module](https://github.com/isislab-unisa/alfresco-sftp)


## Steps

1. Clone the [VM Lab main repository](https://github.com/isislab-unisa/vm-lab) to your machine.

    ```sh
    git clone https://github.com/isislab-unisa/vm-lab.git
    ```
### Database configuration

2. Connect to PostgreSQL: 
   - Via the `psql` command line tool.
   - Via the PyCharm query console, after defining the PostgreSQL data source.

3. Create the database by executing this query:

    ```sql
    CREATE DATABASE "vm-lab"
        WITH
        OWNER = postgres -- or another user
        ENCODING = 'UTF8'
        LOCALE_PROVIDER = 'libc'
        CONNECTION LIMIT = -1
        IS_TEMPLATE = False;
    ```

3. Create the tables by executing the `init-db.sql` query file, or by copy and pasting its content in the console.

### Application configuration

4. Create the Python venv:

    ```sh
    python -m venv venv
    ```

5. Enable the Python venv:  

    **Linux/macOS**
    ```sh
    source venv/bin/activate
    ```
    **Windows Powershell**
    ```powershell
    venv\Scripts\Activate.ps1
    ```

6. Install the project dependencies from the `requirements.txt` file:

    ```sh
    pip install -r requirements.txt
    ```

7. Edit the `first_users.yaml` file to define initial users.

    > [!CAUTION]
    > Do not include sensitive credentials.
    > Use simple default values and change them later via the system UI.

    ```yaml
    first_users:
        # Example User 1
        - username: jsmith
        email: jsmith@gmail.com
        first_name: John
        last_name: Smith
        password: abc
        role: admin
        
        # Example User 2
        - username: rbriggs
        email: rbriggs@gmail.com
        first_name: Rebecca
        last_name: Briggs
        password: def
        role: regular
    ```

8. Edit the `template_secrets.toml` file to configure the settings of the system. In this case, you should edit the entire file to match your actual local environment (like the database user).

9. Rename the `template_secrets.toml` file to `secrets.toml` and move it to the `.streamlit` folder.

    ```sh
    mv template_secrets.toml .streamlit/secrets.toml
    ```

## Running the application

There are three ways to run the application.

### Streamlit command

This is the default command to run the application from the command line.

```shell
streamlit run app.py
```

### Scripts

In the main repository there are two scripts, `run_unix.sh` and `run_windows`. Use them to automatically start the venv and run the application.

**Linux/macOS**
```sh
./run_unix.sh
```

**Windows**
```cmd
run_windows.bat
```

### PyCharm

If you're using PyCharm, you can use the `Streamlit Run App` run configuration included in the `.idea` folder.

![PyCharm Streamlit Run App](images/Pycharm-Streamlit-Run-App.png)
