TODO: Give description

## Authenticator Creation

A summary of the **`get_or_create_authenticator_object()`** function in `backend/authentication/authenticator_creation.py`.

```mermaid
flowchart TD

  %% Grouping related processes
  subgraph Database_Operations ["Database Operations"]
    GetDbConnection@{shape: cyl, label: "Get DB Connection"}
    FetchUsers@{label: "Fetch Users"}
    OrganizeCredentials@{shape: stadium, label: "Organize Credentials"}
  end
  style Database_Operations fill:#5f3c2599

  subgraph Session_State_Operations ["Session State Operations"]
    SetAuthenticator["Set Authenticator"]
    GetAuthenticator["Get Authenticator"]
  end
  style Session_State_Operations fill:#2a5d3399

  Start@{shape: circ, label: "Start"}
  Stop@{shape: dbl-circ, label: "Stop"}

  AuthenticatorExistsCheck{Authenticator Exists?}
  ReturnAuthenticator@{shape: stadium, label: "Return Authenticator"}
  GetAuthenticationCookie@{label: "Get Authentication Cookie"}
  InstantiateAuthenticator@{shape: stadium, label: "Instantiate Authenticator"}

  Start -->  GetAuthenticator
  GetAuthenticator --> AuthenticatorExistsCheck
  AuthenticatorExistsCheck -- "Yes" --> ReturnAuthenticator
  ReturnAuthenticator --> Stop
  AuthenticatorExistsCheck -- "No, create the Authenticator Object" --> GetDbConnection
  GetDbConnection --> FetchUsers
  FetchUsers --> OrganizeCredentials
  OrganizeCredentials --> GetAuthenticationCookie
  GetAuthenticationCookie --> InstantiateAuthenticator
  InstantiateAuthenticator --> SetAuthenticator
  SetAuthenticator --> ReturnAuthenticator
```

## Authenticator Manipulation

These functions are in `backend/authentication/authenticator_manipulation.py`.

The `add_new_user_to_authenticator_object()` function does two jobs:
- Adds a new user to the current session's authenticator object
- Edits an existing user in the current session's authenticator object

The removal process is done in the `remove_user_in_authenticator_object()` function.

```mermaid
flowchart TD
  %% Subgraph: Session State Operations
  subgraph Session_State_Operations ["Session State Operations"]
    UpdateAuthenticator@{label: "Set Authenticator"}
  end
  style Session_State_Operations fill:#2a5d3399

  Start@{shape: circ, label: "Start"}
  Stop@{shape: dbl-circ, label: "Stop"}

  GetOrCreateAuthenticatorObject@{shape: subproc, label: "Get Or Create Authenticator Object"}
  CheckOperation{Operation}
  RemoveOldUser@{label: "Remove Old User"}
  EditRemoveOldUser@{label: "Remove Old User"}
  AddNewUser@{label: "Add New User"}
  Fork@{shape: fork}
  Join@{shape: fork}
  Merge@{shape: diamond, label: " "}

  Start --> GetOrCreateAuthenticatorObject
  GetOrCreateAuthenticatorObject --> CheckOperation
  CheckOperation --> Fork
  Fork -- "Add New User" --> AddNewUser
  Fork -- "Edit User" --> EditRemoveOldUser
  EditRemoveOldUser --> AddNewUser
  Fork -- "Remove User" --> RemoveOldUser
  AddNewUser --> Join
  RemoveOldUser --> Join
  Join --> Merge
  Merge --> UpdateAuthenticator
  UpdateAuthenticator --> Stop
```

## Current User Data Getter

These functions are in `backend/authentication/current_user_data.py`.

They gather data about the current user from the session state:
- Role
- Full Name (First/Last name)
- Username
- Email
- Login status (logged-in: `True`, not logged-in: `False`)

> [!NOTE]
> Streamlit-Authenticator puts the role in the session state with key `"roles"`.