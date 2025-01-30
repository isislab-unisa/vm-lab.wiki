## Types of Users

(WIP) There are in total 6 types of users:
- `Unregistered` (not saved on the db): Someone who hasn't logged in, can only log in or create a new account
- `New User`: Someone who has requested to create a new account
- `Regular`: Someone who can access to a limited set of the standard operations 
- `Sidekick`: Someone who can access to all the standard operations
- `Manager`: Can view other users and connect to other people's vms
- `Admin`: Can do everything and change the type of user to `Manager`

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
| **Manager**         |   ✔️  |    ✔️    |    ✔️   |   ⚠️  |    ⚠️   |
| **Admin**           |   ✔️  |    ✔️    |    ✔️   |   ⚠️  |    ⚠️   |


| _Assigned VMs_   | View | Connect | Create and Assign to Regular | Edit | Delete |
|------------------|:----:|:-------:|:----------------------------:|:----:|:------:|
| **Unregistered** |   ❌  |    ❌    |               ❌              |   ❌  |    ❌   |
| **New User**     |   ❌  |    ❌    |               ❌              |   ❌  |    ❌   |
| **Regular**      |   ❌  |    ❌    |               ❌              |   ❌  |    ❌   |
| **Sidekick**     |   ❌  |    ❌    |               ❌              |   ❌  |    ❌   |
| **Manager**      |   ✔️  |    ✔️    |               ✔️              |   ✔️  |    ✔️   |
| **Admin**        |   ✔️  |    ✔️    |               ✔️              |   ✔️  |    ✔️   |

Note: only to Regular?


### About Bookmarks

| _Own Bookmarks_  | View | Create | Edit | Delete |
|------------------|:----:|:------:|:----:|:------:|
| **Unregistered** |   ❌  |    ❌   |   ❌  |    ❌   |
| **New User**     |   ❌  |    ❌   |   ❌  |    ❌   |
| **Regular**      |   ⚠️  |    ⚠️   |   ⚠️  |    ⚠️   |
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

