---
title: Design
has_children: false
nav_order: 4
---

# Design


This section describes the architecture and main design decisions of AccessClue. The system was designed to support a simple workflow in which a user submits a webpage URL, the application analyses selected accessibility aspects of that webpage, and the results are returned through a graphical web interface.

## Architecture

AccessClue follows a **client-server architecture** that separates the graphical user interface from the accessibility-analysis logic.

The system consists of two main layers:

- **Web interface:** provides the interaction with the user. It allows a webpage URL to be submitted and presents the results of the analysis.
- **Backend application:** receives the analysis request, retrieves the target webpage, performs the accessibility checks, calculates the corresponding evaluations, and generates improvement suggestions.

Within the backend, the main responsibilities are further separated into:

- webpage content analysis;
- score and risk calculation;
- suggestion generation;
- API and request handling.

This separation keeps the main responsibilities of the application distinct and makes the system easier to understand and maintain.

A more complex architecture, such as microservices or an event-driven architecture, was not necessary for the current scope of AccessClue. The application has a single main workflow, does not require persistent application state, and does not contain independently deployable services.

### Architectural Overview

The following component diagram provides a high-level representation of the main components of AccessClue and their interactions.

![AccessClue architectural overview](../../pictures/architecture-diagram.png)

*Figure 1 – AccessClue architectural overview.*

The web interface sends the submitted URL to the backend application. The backend retrieves the target webpage and performs the supported image, link, and readability analyses. The resulting information is used to calculate scores and risk levels and to generate improvement suggestions before the complete result is returned to the web interface.

## Infrastructure

AccessClue requires only a limited infrastructure.

The main runtime components are:

- a **web browser**, used to access the graphical interface;
- an **application server**, responsible for serving the application and executing the analysis;
- an **Internet connection**, required to retrieve the webpage selected by the user.

The browser communicates with the backend through HTTP. The backend also communicates through HTTP with the external webpage submitted for analysis.

The current version does not require a database, message broker, queue, cache, or other dedicated data-storage infrastructure because analyses are performed on demand and their results are not persistently stored.

The application can currently be executed locally, with the frontend and backend running on the same machine. A dedicated production infrastructure is therefore not required for the current version.

## Modelling

### Domain Modelling

The central domain concept of AccessClue is the **accessibility analysis** of a webpage.

An accessibility analysis is associated with a target URL and consists of three main analysis areas:

- image accessibility;
- link accessibility;
- text readability.

Each area produces information about the detected issues and contributes to the category-specific and overall evaluation of the webpage. Improvement suggestions are generated based on the results of these analyses.

Because the application has a limited domain and a single principal workflow, a more complex Domain-Driven Design decomposition into multiple bounded contexts was not necessary.

### Object-Oriented Modelling

AccessClue does not require a complex object-oriented domain model. The application mainly processes structured data through specialised analysis and evaluation functions.

The main information handled during an analysis includes:

- the target URL;
- the retrieved webpage content;
- image-analysis results;
- link-analysis results;
- readability-analysis results;
- category scores and risk levels;
- improvement suggestions;
- the overall analysis result.

These elements exist for the duration of the analysis and are used to construct the result returned to the user.

### Distributed-System Modelling

AccessClue is not composed of multiple independently managed services and therefore does not require a distributed domain model.

Network communication occurs in two places: between the browser and the application backend, and between the backend and the external webpage being analysed. No application state is distributed across different services.

## Interaction

The main system interaction begins when the user submits a webpage URL through the graphical interface.

The workflow is:

1. The user enters the URL of a webpage.
2. The web interface sends an analysis request to the backend.
3. The backend retrieves the target webpage.
4. The webpage content is analysed for image accessibility, link accessibility, and text readability.
5. The results of the individual analyses are evaluated.
6. Category scores and risk levels are calculated.
7. An overall evaluation is produced.
8. Improvement suggestions are generated based on the detected issues.
9. The complete analysis result is returned to the web interface.
10. The results are presented to the user.

The interaction follows a synchronous **request-response pattern**: each analysis is explicitly initiated by the user, and the corresponding result is returned when the processing of that request is complete.

The following sequence diagram represents the interaction between the main components during an accessibility analysis.

![AccessClue analysis sequence](../../pictures/sequence-diagram.png)

*Figure 2 – AccessClue analysis sequence.*

## Behaviour

AccessClue is **stateless with respect to its users**. Each analysis request is processed independently and does not depend on previous analyses.

When a request is received, the application retrieves the specified webpage, performs the supported analyses, evaluates the results, generates the corresponding suggestions, and returns the complete result to the user.

The current version does not maintain user sessions, user profiles, or a persistent history of previous analyses.

## Data-related Aspects

AccessClue does not require persistent application storage in its current version.

The URL submitted by the user and the webpage content retrieved during the analysis are processed as part of the request. The resulting analysis data is then used to construct the response presented through the web interface.

No database is used to store user accounts, submitted URLs, or previous analysis results. Consequently, the current architecture does not require a persistent data model.

The data exchanged between the frontend and backend consists of the analysis request and the structured analysis result returned by the application.

