---
title: Deployment
has_children: false
nav_order: 8
---

# Deployment

This section describes the operations required to run AccessClue. The current version of the application is designed to run locally and does not require a dedicated production server or external infrastructure.

## User Installation

AccessClue is accessed through a web browser. Once the application is running, the user does not need to install additional software or configure an account to interact with it.

For local execution, the project must first be downloaded or cloned from the GitHub Artifact repository:

https://github.com/unibo-dtm-se-2324-AccessClue/Artifact

The machine running the application requires **Python** and an Internet connection, since AccessClue needs to retrieve the webpages submitted for analysis.

It is recommended to create a Python virtual environment before installing the project dependencies.

From the project directory, the backend can be prepared using the following commands.

### Windows

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

### macOS / Linux

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

Once the server has started, the application can be accessed through a web browser at:

`http://127.0.0.1:8000`

The server can be stopped by pressing `Ctrl+C` in the terminal where Uvicorn is running.

No additional configuration files, environment variables, user accounts, or external services are required for the current version.

## Server-side Installation

The current version of AccessClue is not deployed on a dedicated production server. The FastAPI application and the frontend are served locally by the same application.

The backend uses **Uvicorn** as its ASGI server. The frontend files are served by the FastAPI application, allowing the complete application to be accessed through a single local server.

A separate web server, database, message broker, cache, or other server-side infrastructure is not required.

If AccessClue were deployed to a remote server in the future, the server would need to provide a compatible Python environment, install the dependencies listed in `requirements.txt`, and run the FastAPI application using an appropriate ASGI server. The server would also require Internet access in order to retrieve external webpages for analysis.
