## Fernet
Fernet is used to encrypt/decrypt the _passwords and SSH keys_ of the **VMs**.

The fernet object is created in `backend/fernet_encryption.py`.


## Bcrypt
Bcrypt is used to encrypt/decrypt the _passwords_ of the **Users**.

The bcrypt object is imported directly in the User model (`backend/models/user.py`).