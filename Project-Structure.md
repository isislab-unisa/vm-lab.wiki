![Development Badge](https://img.shields.io/badge/Development-blue?style=for-the-badge&logo=htmx&logoColor=white&labelColor=black)

## Overview
This project is organized into multiple sections, each responsible for a key aspect of the application's functionality.

1. Backend: Core logic, data processing, and API integrations.
2. Frontend: User interface and interactivity, primarily using Streamlit.
3. Utilities: Helper functions, tools, and reusable code modules.
4. Configuration & Setup: Environment configuration, deployment and run scripts.

```mermaid
graph TD
    Config[Configuration]
    User[fa:fa-user User]
    Frontend[Frontend]
    Backend[Backend]
    Utils[Utilities]

    User -->|uses| Frontend
    Frontend -->|uses| Utils
    Backend -->|provides data| Frontend
    Config -->|configures| Backend
    Config -->|configures| Frontend


```