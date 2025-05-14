![VM Lab](https://img.shields.io/badge/VM%20Lab-%235095B7?style=for-the-badge)
![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

## Overview
Provides methods for password and SSH key encryption/decryption for sensitive data, like users passwords and VMs SSH Keys.

## Prerequisites
The `.streamlit/secrets.toml` file must have a valid Fernet cipher key that can be generated in two ways:
- In the terminal:
    ```sh
    openssl rand -base64 32
    ```
- In the Python console:
    ```python
    >>> from cryptography.fernet import Fernet
    >>> Fernet.generate_key()
    ```
## Two libraries

### Fernet
Fernet is used to encrypt/decrypt the _passwords and SSH keys_ of the **VMs** (in the [VM Table](Database-Models#tables)).

The fernet object is created in `backend/fernet_encryption.py`.


### Bcrypt
Bcrypt is used to encrypt/decrypt the _passwords_ of the **Users** (in the [User Table](Database-Models#tables)).

The bcrypt object is imported directly in the User model (`backend/models/user.py`).