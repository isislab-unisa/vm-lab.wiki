![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=openbugbounty&logoColor=white&labelColor=black)

This project is organized into multiple sections, each responsible for a key aspect of the application's functionality.

1. [Backend](Backend): Core logic, data processing, and database integration.
2. [Frontend](Frontend): User interface and interactivity, primarily using Streamlit.
3. [Utilities](Utilities): Helper functions and exceptions.
4. [Configuration & Setup](Configuration-&-Setup): Environment configuration, deployment and run scripts.

```mermaid
graph TD
    Config[Configuration]:::config
    User(User):::user
    Frontend[Frontend]:::frontend
    Backend[Backend]:::backend
    Utils[Utilities]:::utils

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