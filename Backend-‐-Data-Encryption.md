## Fernet
Fernet is used to encrypt/decrypt the passwords and SSH keys of the VMs.

The fernet object is created in `backend/fernet_encryption.py`.


## Bcrypt
Bcrypt is used to encrypt/decrypt the password of a User.

The bcrypt object is imported directly in the User model (`backend/models/user.py`).