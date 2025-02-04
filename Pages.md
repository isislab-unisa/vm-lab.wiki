## Creating a new page
The code for each page must be in the `/pages` folder. 
Each page should also be specified in the `PageNames` class in `/frontend/page_names.py` like this:

```python
DESCRIPTIVE_PAGE_NAME = "pages/page_name.py"
```

### Template for a page
```python
import streamlit as st

from frontend.page_options import page_setup

psd = page_setup(
    # Options for the page
)

# Page code
```


## Pages descriptions

|                             |       Who can access this page      | Description                                                                                                                          |
|-----------------------------|:-----------------------------------:|--------------------------------------------------------------------------------------------------------------------------------------|
| **ERROR**                   |               All              | An error page                                                                                                                        |
| **YOU_ARE_IN_WAITING_LIST** |              _New User_             | A page that notifies that the user is in the waiting list                                                                            |
| **REGISTER**                |            _Unregistered_           | A page to register to the system                                                                                                     |
| **LOGIN**                   |            _Unregistered_           | A page for the login                                                                                                                 |
| **LOGOUT**                  |      All except _Unregistered_      | A page for the logout                                                                                                                |
| **FORGOT_CREDENTIALS**      |            _Unregistered_           | A page to get forgotten credentials (WIP)                                                                                            |
| **MAIN_DASHBOARD**          | _Admin, Manager, Regular, Sidekick_ | The main page where the user can create, delete, select and view its own (and others, if it's an admin or manager) VMs and Bookmarks |
| **USER_SETTINGS**           |      All except _Unregistered_      | A page to change password, email, username and full name                                                                             |
| **VM_CONNECTION**           | _Admin, Manager, Regular, Sidekick_ | A page for the VM connection with the terminals and file explorers                                                                   |
| **MANAGE_USER_LIST**        |           _Admin, Manager_          | A page to see all the users in the system                                                                                            |
| **MANAGE_WAITING_LIST**     |           _Admin, Manager_          | A page to see all the new users in the waiting list                                                                                  |
| **DETAILS_VM**              |      _Admin, Manager, Regular_      | A page to see and edit the details of a VM                                                                                           |
| **DETAILS_USER**            |           _Admin, Manager_          | A page to see the details of a user and change some authorizations for them                                                          |





