---
title: Development
has_children: false
nav_order: 5
---

# Development

This section describes the development process of AccessClue, including the use of version control, the main implementation choices, and the technologies used to build the application.

## DVCS

Git was used as the Distributed Version Control System (DVCS), while GitHub was used to host and share the project repositories.

The project was developed collaboratively within a dedicated GitHub organization. The source code is maintained in the `Artifact` repository, while the project report is maintained separately in the `Report` repository.

Development was primarily carried out on the `main` branch. Given the limited size of the project and the small development team, a complex branching strategy was not necessary. Changes were committed and pushed to the shared repositories as the project evolved.

Commit messages were used to briefly describe the corresponding changes to the project. Git also allowed the team members to keep their local copies synchronized with the shared repositories and maintain a history of the development process.

The project did not require a formal pull-request or code-review workflow. Coordination between team members was handled directly due to the small size of the team and the relatively limited scope of the application.

## Implementation Details

### Communication

AccessClue uses **HTTP** for communication between the web interface and the backend API. HTTP is appropriate for the application because the main interaction follows a request-response model: the frontend submits a webpage URL and the backend returns the corresponding accessibility analysis.

The backend exposes two main API endpoints:

- `POST /api/analyze` receives a webpage URL and returns the accessibility analysis.
- `GET /api/health` provides a basic health-check endpoint.

The backend also uses HTTP to retrieve the content of the external webpage specified by the user. This operation is performed asynchronously using HTTPX.

The application does not require persistent bidirectional communication or real-time updates, so technologies such as WebSockets are unnecessary.

### Data Representation

Data exchanged between the frontend and backend is represented using **JSON**.

The frontend sends the URL to be analysed to the backend, while the backend returns structured analysis results containing information about the analysed categories, detected issues, scores, risk levels, and improvement suggestions.

JSON was selected because it is lightweight, human-readable, and directly supported by web technologies and the backend framework.

### Accessibility Analysis and Scoring

AccessClue performs its accessibility analysis by retrieving the HTML content of the webpage submitted by the user and examining three categories: images, links, and text readability.

**Image analysis** examines the alternative text associated with HTML images. The application identifies potentially problematic conditions, including missing, empty, insufficiently descriptive, or generic alternative text.

**Link analysis** examines hyperlinks to identify potentially inadequate descriptions, including missing link text, excessively short descriptions, generic expressions, and repetitive link text.

**Readability analysis** evaluates textual content using the Gulpease readability index, which is designed for Italian-language texts.

The scoring logic is implemented in `scores.py`, which calculates category-specific scores, risk levels, and an overall evaluation.

The overall score combines the three categories using the following weights:

- **Images:** 35%
- **Links:** 25%
- **Text readability:** 40%

The application assigns risk levels of low, medium, or high and an overall grade ranging from A to F. Improvement suggestions are generated through `suggestions.py` based on the issues detected during the analysis.

These evaluations provide a preliminary assessment of potential accessibility problems and do not constitute a complete accessibility audit or certification of WCAG compliance.

### Data Storage

AccessClue does not use a database. Each analysis is performed when requested and its result is returned directly to the user.

Since the current application does not provide user accounts, saved analyses, or analysis history, persistent storage and database-query technologies such as SQL or NoSQL are not required.

### Authentication and Authorization

The current version of AccessClue does not require authentication or authorization.

The application provides the same functionality to all users and does not contain user accounts or privileged roles. Consequently, authentication mechanisms such as OAuth or JWT and authorization mechanisms such as RBAC or ABAC are not required.

## Technological Details

### Backend

The backend was developed using **Python** and **FastAPI**.

Python was selected because of its readability, rapid development capabilities, and extensive ecosystem of libraries for web and HTML processing. FastAPI provides a lightweight framework for exposing the analysis functionality through an HTTP API.

The backend is divided into components with different responsibilities:

- `main.py` defines the FastAPI application, exposes the API endpoints, and serves the frontend.

- `analyzer.py` retrieves and analyses webpage content, including images, links, and textual content.

- `scores.py` calculates category scores, risk levels, and the overall evaluation.

- `suggestions.py` generates improvement suggestions according to the issues detected during the analysis.

The backend uses **HTTPX** to retrieve external webpages asynchronously and **Beautiful Soup** to parse and inspect their HTML content.

**Pydantic** is used for API request validation, while **Uvicorn** is used as the ASGI server for running the FastAPI application.

### Frontend

The graphical user interface was developed using **HTML, CSS, and JavaScript**.

HTML defines the structure of the interface, CSS is used for its visual presentation, and JavaScript handles the interaction with the backend API and dynamically displays the analysis results.

A separate frontend framework was not necessary because the interface is relatively small and the application's interaction flow can be implemented effectively using standard web technologies.

### Main Dependencies

The main technological dependencies of AccessClue are:

| Technology | Purpose |
| --- | --- |
| **Python** | Backend programming language |
| **FastAPI** | Web API framework |
| **Uvicorn** | ASGI application server |
| **HTTPX** | Retrieval of webpages through HTTP |
| **Beautiful Soup** | Parsing and analysis of HTML content |
| **Pydantic** | Validation and representation of API request data |
| **HTML** | Structure of the web interface |
| **CSS** | Visual presentation of the web interface |
| **JavaScript** | Frontend interaction and communication with the API |

AccessClue does not depend on external cloud services or third-party APIs to perform its core accessibility analysis. The main external dependency at runtime is the availability of the webpage submitted by the user.

