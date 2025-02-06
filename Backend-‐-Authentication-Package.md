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
### 