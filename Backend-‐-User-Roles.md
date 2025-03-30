## Types of Users

There are six types of users:
- **Unregistered**: A visitor who hasn't logged in and can only log in or create a new account (_not actually tracked by the system_).
- **New User**: Someone who has requested to create an account and is awaiting approval.
- **Regular**: A standard user with access to a limited set of operations.
- **Sidekick**: A power user with full access to standard operations.
- **Manager**: A supervisor who can view other users and connect to their virtual machines (if they're shared by the user).
- **Admin**: The highest authority, capable of performing all actions, including promoting users to Manager.

## Access Control List

### About Virtual Machines

| _Own VMs_        | View | Connect | Create | Delete | Edit |
|------------------|------|---------|--------|--------|------|
| **Unregistered** | ❌    | ❌       | ❌      | ❌      | ❌    |
| **New User**     | ❌    | ❌       | ❌      | ❌      | ❌    |
| **Regular**      | ✔️    | ❌       | ❌      | ❌      | ❌    |
| **Sidekick**     | ✔️    | ✔️       | ✔️      | ✔️      | ✔️    |
| **Manager**      | ✔️    | ✔️       | ✔️      | ✔️      | ✔️    |
| **Admin**        | ✔️    | ✔️       | ✔️      | ✔️      | ✔️    |


| _Other Users's VMs_ | View | Connect | Create | Edit | Delete |
|---------------------|:----:|:-------:|:------:|:----:|:------:|
| **Unregistered**    |   ❌  |    ❌    |    ❌   |   ❌  |    ❌   |
| **New User**        |   ❌  |    ❌    |    ❌   |   ❌  |    ❌   |
| **Regular**         |   ❌  |    ❌    |    ❌   |   ❌  |    ❌   |
| **Sidekick**        |   ❌  |    ❌    |    ❌   |   ❌  |    ❌   |
| **Manager**         |   🟡  |    🟡    |    🟡   |   🟡  |    🟡   |
| **Admin**           |   ✔️  |    ✔️    |    ✔️   |   ✔️  |    ✔️   |

_🟡: Depends on the configuration file in the secrets_


| _Assign VMs_     | View Assigned To | View all Assigned | Connect Assigned To | Connect all Assigned | Create and Assign to | Edit | Delete |
|------------------|:----------------:|:-----------------:|:-------------------:|:--------------------:|:----------------------:|:----:|:------:|
| **Unregistered** |         ❌        |         ❌         |          ❌          |           ❌          |            ❌           |   ❌  |    ❌   |
| **New User**     |         ❌        |         ❌         |          ❌          |           ❌          |            ❌           |   ❌  |    ❌   |
| **Regular**      |         ✔️        |         ❌         |          ✔️          |           ❌          |            ❌           |   ❌  |    ❌   |
| **Sidekick**     |         ✔️        |         ❌         |          ✔️          |           ❌          |            ❌           |   ❌  |    ❌   |
| **Manager**      |         ❌        |         ✔️         |          ❌          |           ✔️          |            ✔️           |   ✔️  |    ✔️   |
| **Admin**        |         ❌        |         ✔️         |          ❌          |           ✔️          |            ✔️           |   ✔️  |    ✔️   |


### About Bookmarks

| _Own Bookmarks_  | View | Create | Edit | Delete |
|------------------|:----:|:------:|:----:|:------:|
| **Unregistered** |   ❌  |    ❌   |   ❌  |    ❌   |
| **New User**     |   ❌  |    ❌   |   ❌  |    ❌   |
| **Regular**      |   ❌  |    ❌   |   ❌  |    ❌   |
| **Sidekick**     |   ✔️  |    ✔️   |   ✔️  |    ✔️   |
| **Manager**      |   ✔️  |    ✔️   |   ✔️  |    ✔️   |
| **Admin**        |   ✔️  |    ✔️   |   ✔️  |    ✔️   |


### About Users

| _User_           | Login | Registration | Edit Credentials |
|------------------|:-----:|:------------:|:----------------:|
| **Unregistered** |   ✔️   |       ✔️      |         ❌        |
| **New User**     |   ❌   |       ❌      |         ✔️        |
| **Regular**      |   ❌   |       ❌      |         ✔️        |
| **Sidekick**     |   ❌   |       ❌      |         ✔️        |
| **Manager**      |   ❌   |       ❌      |         ✔️        |
| **Admin**        |   ❌   |       ❌      |         ✔️        |


| _Other Users_    | View | Block | Waiting List Management |
|------------------|:----:|:-----:|:-----------------------:|
| **Unregistered** |   ❌  |   ❌   |            ❌            |
| **New User**     |   ❌  |   ❌   |            ❌            |
| **Regular**      |   ❌  |   ❌   |            ❌            |
| **Sidekick**     |   ❌  |   ❌   |            ❌            |
| **Manager**      |   ✔️  |   ✔️   |            ✔️            |
| **Admin**        |   ✔️  |   ✔️   |            ✔️            |


| _Promote User_   | To Regular | To Sidekick | To Manager | To Admin |
|------------------|------------|-------------|------------|----------|
| **Unregistered** | ❌          | ❌           | ❌          | ❌        |
| **New User**     | ❌          | ❌           | ❌          | ❌        |
| **Regular**      | ❌          | ❌           | ❌          | ❌        |
| **Sidekick**     | ❌          | ❌           | ❌          | ❌        |
| **Manager**      | ✔️          | ✔️           | ❌          | ❌        |
| **Admin**        | ✔️          | ✔️           | ✔️          | ❌        |


### About Page Access

See [this file](https://github.com/isislab-unisa/vm-lab/blob/main/frontend/page_names.py) to see the actual page names.

| _Pages: Access_  | REGISTRATION | FORGOT_CREDENTIALS | LOGIN | WAIT | LOGOUT |
|------------------|:------------:|:------------------:|:-----:|:----:|:------:|
| **Unregistered** |       ✔️      |          ✔️         |   ✔️   |   ❌  |    ❌   |
| **New User**     |       ❌      |          ❌         |   ❌   |   ✔️  |    ✔️   |
| **Regular**      |       ❌      |          ❌         |   ❌   |   ❌  |    ✔️   |
| **Sidekick**     |       ❌      |          ❌         |   ❌   |   ❌  |    ✔️   |
| **Manager**      |       ❌      |          ❌         |   ❌   |   ❌  |    ✔️   |
| **Admin**        |       ❌      |          ❌         |   ❌   |   ❌  |    ✔️   |


| _Pages: Main_    | YOU_MUST_WAIT | USER_SETTINGS | VM_CONNECTION | MAIN_PAGE_DASHBOARD | VM_SETTINGS |
|------------------|:-------------:|:-------------:|:-------------:|:-------------------:|:-----------:|
| **Unregistered** |       ❌       |       ❌       |       ❌       |          ❌          |      ❌      |
| **New User**     |       ✔️       |       ✔️       |       ✔️       |          ❌          |      ❌      |
| **Regular**      |       ❌       |       ✔️       |       ✔️       |          ✔️          |      ❌      |
| **Sidekick**     |       ❌       |       ✔️       |       ✔️       |          ✔️          |      ✔️      |
| **Manager**      |       ❌       |       ✔️       |       ✔️       |          ✔️          |      ✔️      |
| **Admin**        |       ❌       |       ✔️       |       ✔️       |          ✔️          |      ✔️      |


| _Pages: Users Management_ | USERS_LIST | USER_VIEW | WAITING_LIST |
|---------------------------|:----------:|:---------:|:------------:|
| **Unregistered**          |      ❌     |     ❌     |       ❌      |
| **New User**              |      ❌     |     ❌     |       ❌      |
| **Regular**               |      ❌     |     ❌     |       ❌      |
| **Sidekick**              |      ❌     |     ❌     |       ❌      |
| **Manager**               |      ✔️     |     ✔️     |       ✔️      |
| **Admin**                 |      ✔️     |     ✔️     |       ✔️      |


---
## Enum
The roles enum in the code is stored in `backend/role.py`.
