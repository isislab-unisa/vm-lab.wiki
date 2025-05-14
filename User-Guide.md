![VM Lab](https://img.shields.io/badge/VM%20Lab-%235095B7?style=for-the-badge)
![Introduction Badge](https://img.shields.io/badge/Introduction-red?style=for-the-badge&logo=bookstack&logoColor=white&labelColor=black)

Welcome to **VM Lab**! This guide will help you get started with managing your virtual machines (VMs), users, and bookmarks through the web interface.


## Table of Contents

- [Table of Contents](#table-of-contents)
- [Logging-in and registration](#logging-in-and-registration)
  - [Register](#register)
  - [Login](#login)
  - [Waiting list](#waiting-list)
- [Dashboard overview](#dashboard-overview)
- [Managing Virtual Machines (VMs)](#managing-virtual-machines-vms)
  - [Add a VM](#add-a-vm)
  - [Edit a VM](#edit-a-vm)
  - [Delete a VM](#delete-a-vm)
  - [Assign a VM](#assign-a-vm)
  - [Connect to a VM](#connect-to-a-vm)
- [Managing bookmarks](#managing-bookmarks)
- [User settings](#user-settings)
  - [Change username](#change-username)
  - [Change email](#change-email)
  - [Change password](#change-password)
  - [Change name and surname](#change-name-and-surname)
- [User management (Admins/Managers)](#user-management-adminsmanagers)
  - [Approve or deny New Users](#approve-or-deny-new-users)
    - [Edit user roles](#edit-user-roles)
  - [Disable, re-enable, or delete users](#disable-re-enable-or-delete-users)


## Logging-in and registration

### Register
Click on the "Register" link in the sidebar. Fill in your details and submit.

![image](images/register.png)

### Login
Use your username and password to login.

![image](images/login.png)

### Waiting list
After registering, your account will be added to a waiting list. You will not be able to access the platform until an admin or manager reviews and approves your registration.

![image](images/on_a_waiting_list.png)


## Dashboard overview
After being approved and logging in, you will see your dashboard. The sidebar menu adapts to your role (Admin, Manager, Sidekick, Regular User) and provides access to:

- **My VMs**: List and manage your owned VMs.
- **Assigned VMs**: (If applicable) VMs assigned to you.
- **Bookmarks**: Manage your bookmarks.
- **User Settings**: Change your account details.
- **User Management**: (Admins/Managers only) Manage users and waiting list.

![image](images/dashboard.png)


## Managing Virtual Machines (VMs)

### Add a VM

1. Go to "My VMs".
2. Click "Add VM".
3. Fill in the VM details (name, host, port, username, password/SSH key).
4. Click "Save".

![image](images/add_vm.png)

### Edit a VM

1. In the VM list, click "Edit" next to the VM.
2. Update the details as needed.
3. Click "Edit" to save changes.

![image](images/edit_vm.png)

### Delete a VM

1. In the VM list, click "Delete" next to the VM.
2. Confirm the deletion in the dialog.

![image](images/delete_vm.png)

### Assign a VM

>(Admins/Managers only)

1. Go to "Assigned VMs".
2. Click "Assign a new VM".
3. Select the user and fill in VM details.
4. Click "Save".

![image](images/assign.png)

### Connect to a VM

1. In the VM list, click "Connect".
2. If no authentication method has been saved, input the password.
3. You will be moved to the page with the terminal and file explorer.

![image](images/connection.png)

## Managing bookmarks

1. Go to "Bookmarks" in your dashboard.
2. Click "Add Bookmark" to add a new one (the link must start with `www` to be an actual link).
3. Edit or delete bookmarks using the corresponding buttons.
4. Open the bookmark by clicking on the link.

![image](images/bookmark.png)

## User settings

![image](images/user_settings.png)

### Change username
Go to "User Settings" and use the "Change Username" form.  

> [!WARNING]
>You will be logged out after changing your username.

### Change email
Use the "Change Email" form in "User Settings".

### Change password
1. Use the "Change Password" form.  

2. Enter your current password and the new password twice.

### Change name and surname
Use the "Change Name and Surname" form. You can change either or both fields.

## User management (Admins/Managers)

![image](images/manage_users.png)

### Approve or deny New Users

1. Go to "Manage Waiting List".
2. Click "Accept" or "Deny" for each user.
3. Assign a role when accepting.

![image](images/manage_waiting_list.png)

#### Edit user roles

1. Go to "Manage Users".
2. Click "View" on a user, then use the role change form.

![image](images/change_role.png)

### Disable, re-enable, or delete users

1. In the user details page, use the "Disable User", "Revert Disabling", or "Delete User" buttons.
2. Disabling a user shares all their VMs; deleting removes the user and their VMs.

![image](images/disable_user.png)