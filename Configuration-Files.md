![VM Lab](https://img.shields.io/badge/VM%20Lab-%235095B7?style=for-the-badge)
![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

## Overview
The root directory contains essential configuration and run files for setting up, running, and managing the project:
- `.streamlit` folder: The configuration folder for Streamlit.
  - `config.toml`: Server and client configuration file used by Streamlit.
  - `secrets.toml`: Application configuration file containing all the necessary information.
- `app.py`: Main entry point for the Streamlit application.
- `Dockerfile`: Instructions for building the Docker image for the application.
- `compose.yaml` and `compose-standalone.yaml`: Docker Compose files for orchestrating multi-container setups. The standalone edition only builds the main app and the database.
- `requirements.txt`: Lists all Python dependencies required by the project.
- `init-db.sql`: SQL script to initialize the database schema (see [here](Local-Development-Setup#database-configuration)).
- `first_users.yaml`: YAML file for loading initial user data into the database (see [here](Local-Development-Setup#application-configuration)).
- `template_secrets.toml`: Template for Streamlit secrets configuration (see [here](Local-Development-Setup#application-configuration)).
- `run_unix.sh` and `run_windows.bat`: Scripts to run only the main application (see [here](Local-Development-Setup#provided-scripts)).