---
title: CI/CD
has_children: false
nav_order: 9
---

# CI/CD

This section describes the version-control, integration, and deployment practices adopted for AccessClue.

The project uses **GitHub** for source-code management and collaboration. The application and its documentation are maintained in two separate repositories within the same GitHub organization:

- **Artifact:** contains the AccessClue application source code, including the backend, frontend, and dependencies.
- **Report:** contains the project documentation and the configuration required to generate the report website.

The current workflow distinguishes between the application, which is developed and executed locally, and the project report, which uses GitHub Actions for automated website generation and publication.

## Continuous Integration

The current version of AccessClue does not implement a dedicated Continuous Integration (CI) pipeline for the application.

Source-code changes are developed locally, committed using Git, and pushed to the `Artifact` repository. GitHub provides a shared repository for collaboration and version tracking.

However, commits and pull requests do not currently trigger an automated application-testing pipeline. As described in the Validation section, the implemented functionalities were verified primarily through manual acceptance testing.

A future CI workflow could be implemented using **GitHub Actions** to:

1. Check out the latest application source code.
2. Set up a compatible Python environment.
3. Install the dependencies listed in `backend/requirements.txt`.
4. Execute automated unit and integration tests.
5. Report test results and identify failures before changes are integrated.

Such a workflow could be triggered automatically by pushes and pull requests, improving regression detection and reducing the need for repetitive manual verification.

## Continuous Deployment

The AccessClue application does not currently implement Continuous Deployment (CD).

The application runs locally using **FastAPI and Uvicorn**, as described in the Deployment section. Its frontend and backend are served through the same local application server.

No production hosting platform, remote application server, or automated application-deployment pipeline has been configured.

Consequently, changes pushed to the `Artifact` repository do not automatically update a publicly hosted version of AccessClue.

A possible future extension would involve deploying the application to a suitable hosting environment and configuring a GitHub Actions workflow to deploy validated changes automatically.

## Report Automation

Unlike the application, the project report uses an automated workflow provided by the Software Engineering course template.

The documentation is written in **Markdown** and maintained in the `Report` repository. The repository includes a GitHub Actions workflow designed to build the documentation as a static website and support its publication through **GitHub Pages**.

The report automation follows these steps:

1. Documentation files are modified and committed to the `Report` repository.
2. Changes are pushed to GitHub.
3. The configured GitHub Actions workflow is triggered.
4. The workflow processes the Markdown documentation and generates the static website.
5. The resulting website is published through GitHub Pages when the deployment workflow completes successfully.

This process allows the published documentation to be updated without manually rebuilding the website after every change.

The automation relies on the configuration and GitHub permissions provided by the course template. No additional AccessClue-specific deployment credentials have been configured.

Importantly, this workflow applies only to the **project documentation**. It does not build, test, or deploy the AccessClue application.

## Current CI/CD Workflow

The current development and documentation workflow can be summarised as follows:

| Component | Repository | Integration and Validation | Deployment |
| --- | --- | --- | --- |
| AccessClue application | `Artifact` | Git-based version control and manual testing | Local execution through FastAPI and Uvicorn |
| Project documentation | `Report` | Git-based version control and GitHub Actions workflow | Static website publication through GitHub Pages |

The development process consists of two parallel activities:

1. **Application development:** source-code changes are implemented locally, manually verified, and pushed to the `Artifact` repository.
2. **Documentation management:** report changes are written in Markdown, committed to the `Report` repository, and processed by the course-provided GitHub Actions workflow.

This approach provides version control and automated documentation publication while keeping the application infrastructure simple.

Although the current project does not include automated application testing or deployment, the existing GitHub repository structure provides a foundation for introducing these practices in future development.
