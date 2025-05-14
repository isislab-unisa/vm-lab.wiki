![VM Lab](https://img.shields.io/badge/VM%20Lab-%235095B7?style=for-the-badge)
![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

## Overview
The **frontend** is responsible for the user interface and user interactions, built primarily with Streamlit. It is organized into several key components and directories.


## About pages

### Setup and navigation
Uses `frontend/page_setup.py` and `frontend/page_names.py` to configure page layouts, titles (see [here](Pages)), access control, and navigation between pages. 

The sidebar menu is dynamically rendered based on user roles via sidebar_menu.py.

### Pages: the main content
The `pages` directory contains **individual** Streamlit scripts for each main view, such as:
- Dashboard (`pages/my_vms.py`)
- User settings (`pages/user_settings.py`)
- User management
  - `pages/manage_users.py`
  - `pages/new_users_waiting_list.py`
- VM details (`pages/vm_details.py`)
- Terminal/connection (`pages/terminal.py`)
- Authentication
  - `pages/login.py`
  - `pages/register.py`
  - `pages/logout.py`
  - `pages/forgot_credentials.py` (*still a WIP*)

## About page components

### Forms and click handlers
The `frontend/forms` directory contains reusable form components for user actions, like: 
- Registration
- Editing user info
- VM management
- Bookmarks
- Etc.

While the `frontend/click_handlers` directory contains logic for handling button clicks and dialog interactions.

### Custom components

The `frontend/components` directory provides reusable custom UI elements such as:

- Confirmation dialogs (`frontend/components/confirm.py`)
- Error messages and toasts (`frontend/components/error.py`)
- [Interactive data tables](Interactive-Data-Table) (`frontend/components/interactive_data_table.py`)
- Sidebar menu (`frontend/components/sidebar_menu.py`)