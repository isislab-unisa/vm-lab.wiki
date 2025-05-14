![VM Lab](https://img.shields.io/badge/VM%20Lab-%235095B7?style=for-the-badge)
![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

## Overview
The Access Control List (ACL) and role-based permissions system used in the application.

> [!NOTE]
> For more information about the users, see the [Types of Users](Types-Of-Users) page.

## Role enum class
The file `backend/role.py` centralizes role definitions and provides helper functions for enforcing role-based permissions throughout the application:
- Lists all possible user roles: 
  - `ADMIN`
  - `MANAGER`
  - `SIDEKICK`
  - `REGULAR`
  - `NEW_USER`
- Offers a conversion of a role string to a human-readable string and viceversa.
- Offers role priority and whitelist checking.


## ACL

> [!NOTE]
> The *Unregistered* user is not managed or saved by the application. It is simply a user that has not logged-in.

### About Virtual Machines

| _Own VMs_        | View | Connect | Create | Delete | Edit |
|------------------|------|---------|--------|--------|------|
| **Unregistered** | ❌    | ❌       | ❌      | ❌      | ❌    |
| **New User**     | ❌    | ❌       | ❌      | ❌      | ❌    |
| **Regular**      | ❌    | ❌       | ❌      | ❌      | ❌    |
| **Sidekick**     | ✔️    | ✔️       | ✔️      | ✔️      | ✔️    |
| **Manager**      | ✔️    | ✔️       | ✔️      | ✔️      | ✔️    |
| **Admin**        | ✔️    | ✔️       | ✔️      | ✔️      | ✔️    |


| _Other Users's VMs_ | View | Connect | Create | Edit | Delete |
|---------------------|:----:|:-------:|:------:|:----:|:------:|
| **Unregistered**    |   ❌  |    ❌    |    ❌   |   ❌  |    ❌   |
| **New User**        |   ❌  |    ❌    |    ❌   |   ❌  |    ❌   |
| **Regular**         |   ❌  |    ❌    |    ❌   |   ❌  |    ❌   |
| **Sidekick**        |   ❌  |    ❌    |    ❌   |   ❌  |    ❌   |
| **Manager**         |   🟡  |    🟡    |    ❌   |   🟡  |    🟡   |
| **Admin**           |   🟡  |    🟡    |    ❌   |   🟡  |    🟡   |

> 🟡: _Depends on the configuration file in the secrets_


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

> [!WARNING]
> The page names could change in the future. See [this file](https://github.com/isislab-unisa/vm-lab/blob/main/frontend/page_names.py) to see the actual page names and this [wiki page](Pages) to see how it works.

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
