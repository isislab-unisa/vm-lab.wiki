![VM Lab](https://img.shields.io/badge/VM%20Lab-%235095B7?style=for-the-badge)
![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

This project is organized into multiple sections, each responsible for a key aspect of the application's functionality.

1. [Backend](Backend): Core logic, authentication and database integration.
2. [Frontend](Frontend): User interface and interactivity, primarily using Streamlit.
3. [Utilities](Utilities): Helper functions and exceptions.
4. [Configuration Files](Configuration-Files): Environment configuration, deployment and run scripts.

```mermaid
graph TD
    User(User):::user
    Frontend[Frontend]:::frontend
    Backend[Backend]:::backend
    UtilsConfig[Utilities<br/>and<br/> Configuration]:::utils

    Backend -->|uses| UtilsConfig
    Backend -->|provides data| Frontend
    Frontend -->|uses| UtilsConfig
    User -->|interacts with| Frontend

    classDef user color:#1E90FF;
    classDef frontend color:#BA55D3;
    classDef backend color:#2E8B57;
    classDef utils color:#FF8C00;
```