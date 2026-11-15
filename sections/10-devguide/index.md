---
title: Developer guide
has_children: false
nav_order: 11
---

# Developer Guide

This section provides the information required for a new developer to set up AccessClue, understand its architecture, and contribute to the project.

## Project Organization

The AccessClue project is hosted on GitHub and is divided into two repositories:

- **Artifact:** contains the application source code.
- **Report:** contains the project documentation.

The application source code is available at:

https://github.com/unibo-dtm-se-2324-AccessClue/Artifact

The application is organised into a backend and a frontend:

```text
Artifact/
├── backend/
│   ├── analyzer.py
│   ├── main.py
│   ├── requirements.txt
│   ├── scores.py
│   └── suggestions.py
├── frontend/
│   └── index.html
├── .gitignore
└── README.md
```

The main responsibilities of the source files are:

| File | Responsibility |
| --- | --- |
| `backend/main.py` | Defines the FastAPI application, API endpoints, and connection with the frontend. |
| `backend/analyzer.py` | Retrieves webpages and performs the analysis of images, links, and textual content. |
| `backend/scores.py` | Calculates category scores, risk levels, and the overall evaluation. |
| `backend/suggestions.py` | Generates improvement suggestions based on the detected issues. |
| `backend/requirements.txt` | Lists the Python dependencies required by the backend. |
| `frontend/index.html` | Implements the graphical web interface and its interaction with the backend. |

## Development Environment

A developer needs:

- **Python 3.14:** the version used to run AccessClue successfully during development on Windows and macOS.
- **Git:** for cloning the repository and managing source-code changes.
- **pip:** for installing Python dependencies.
- **A modern web browser:** for accessing and testing the application.
- **An Internet connection:** for retrieving external webpages during analysis.
- **A code editor or IDE:** such as Visual Studio Code.

Other Python versions have not been systematically tested.

No specific IDE configuration is required.

### Cloning the Repository

The application can be obtained using:

```bash
git clone https://github.com/unibo-dtm-se-2324-AccessClue/Artifact.git
cd Artifact
```

It is recommended to create a Python virtual environment to keep the project dependencies isolated from the system Python installation.

### Windows

From the project root directory:

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

### macOS / Linux

From the project root directory:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

Once the server has started, the application can be accessed through a web browser at:

`http://127.0.0.1:8000`

The `--reload` option is useful during development because Uvicorn automatically reloads the application when changes to Python source files are detected.

The server can be stopped by pressing `Ctrl+C` in the terminal.

The application dependencies are specified in `backend/requirements.txt`. The current project uses FastAPI, Uvicorn, HTTPX, Beautiful Soup, lxml, and Pydantic.

## Application Architecture and API

AccessClue follows a client-server architecture.

The frontend provides the graphical interface through which users submit webpage URLs and view the results. The backend is implemented using FastAPI and handles webpage retrieval, accessibility analysis, scoring, and suggestion generation.

The main API endpoints are:

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/api/analyze` | POST | Receives a webpage URL and returns the accessibility analysis results. |
| `/api/health` | GET | Provides a basic health-check endpoint for the application. |

When a user submits a URL, the frontend sends a request to the analysis endpoint.

The backend retrieves the webpage using HTTPX and processes its HTML content using Beautiful Soup. The analysis logic examines image alternative text, hyperlink descriptions, and textual readability.

The results are passed to the scoring and suggestion-generation components, which produce the category evaluations, overall score, risk levels, and improvement recommendations.

Finally, the backend returns the results to the frontend, where they are displayed to the user.

The separation between analysis, scoring, suggestion generation, and presentation facilitates maintenance and future extensions.

## Development Conventions

The project follows a separation of responsibilities between its source files. New contributions should preserve this separation whenever possible.

Changes related to webpage accessibility analysis should primarily concern `analyzer.py`, while scoring logic belongs in `scores.py` and improvement recommendations belong in `suggestions.py`.

API-related changes should be handled in `main.py`, while modifications to the graphical interface belong in `frontend/index.html`.

Python code should use clear and descriptive names for functions and variables and remain consistent with the style of the existing codebase.

Frontend code should similarly maintain clear naming and preserve the existing interface structure.

Developers should avoid introducing unnecessary dependencies and should update `requirements.txt` whenever new Python packages are required.

## Development Workflow

Git is used for version control, and GitHub hosts the shared repository.

A developer contributing to the project should:

1. Clone or update the repository.
2. Set up and activate the Python virtual environment.
3. Install the dependencies from `requirements.txt`.
4. Make the required changes locally.
5. Run the application and verify the modified functionality.
6. Commit the changes using a concise and descriptive commit message.
7. Push the changes to the shared GitHub repository.

The basic commands for committing and pushing changes are:

```bash
git add .
git commit -m "Describe the changes"
git push origin main
```

Pushing changes requires the appropriate permissions for the repository.

The current project does not impose a formal feature-branch or pull-request strategy.

For future development involving a larger team, dedicated feature branches and pull requests would be recommended to allow changes to be reviewed before integration into the main branch.

## Testing Changes

The current version of AccessClue does not include a dedicated automated test suite. Developers should therefore run the application locally after making changes and verify the affected functionality manually.

At minimum, changes affecting the core analysis workflow should be checked by submitting a reachable webpage URL and verifying that:

- The webpage can be retrieved.
- Image analysis is completed.
- Link analysis is completed.
- Readability analysis is completed.
- Scores and risk levels are produced.
- Improvement suggestions are generated when applicable.
- The results are correctly displayed through the web interface.

The Validation section documents the 12 manual acceptance tests performed on AccessClue, all of which passed under the tested conditions.

These tests confirm the expected behaviour of the application for the scenarios examined, but they do not replace systematic unit or integration testing.

Future contributors are encouraged to introduce automated tests for the individual components, particularly for accessibility detection rules, readability calculations, and scoring logic.

## Issues and Contributions

Problems, unexpected behaviour, and proposed improvements can be documented through the GitHub repository.

When reporting an issue, the description should include enough information to reproduce the problem, such as:

- The affected functionality.
- The steps required to reproduce the issue.
- The expected behaviour.
- The observed behaviour.
- Relevant error messages, when available.

Contributions should remain consistent with the scope of AccessClue as a preliminary web accessibility analysis tool.

Developers should preserve the separation between analysis, scoring, suggestion generation, API handling, and presentation to maintain the readability and extensibility of the codebase.


