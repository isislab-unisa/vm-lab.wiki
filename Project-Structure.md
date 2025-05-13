![Development Badge](https://img.shields.io/badge/Development-blue?style=for-the-badge&logo=htmx&logoColor=white&labelColor=black)

## Overview
This project is organized into multiple sections, each responsible for a key aspect of the application's functionality.

1. Backend: Core logic, data processing, and API integrations.
2. Frontend: User interface and interactivity, primarily using Streamlit.
3. Utilities: Helper functions, tools, and reusable code modules.
4. Configuration & Setup: Environment configuration, deployment and run scripts.

<!-- Used for icons in the mermaid graph -->
<link
  href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
  rel="stylesheet"
/>

```mermaid
graph TD
    Config[fa:fa-gears Configuration]:::config
    User[fa:fa-user User]:::user
    Frontend[fa:fa-desktop Frontend]:::frontend
    Backend[fa:fa-server Backend]:::backend
    Utils[fa:fa-toolbox Utilities]:::utils

    User -->|uses| Frontend
    Frontend -->|uses| Utils
    Backend -->|provides data| Frontend
    Config -->|configures| Backend
    Config -->|configures| Frontend

    classDef user color:#1E90FF;
    classDef frontend color:#BA55D3;
    classDef backend color:#2E8B57;
    classDef utils color:#FF8C00;
    classDef config color:#DAA520;
```