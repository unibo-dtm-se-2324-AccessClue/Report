---
title: Concept
has_children: false
nav_order: 2
---

# Concept

AccessClue is a **web application with a graphical user interface** designed to perform a preliminary automated analysis of webpage accessibility. Its purpose is to help users identify common accessibility issues and provide clear information on how the detected problems could be improved.

The application focuses on three main areas:

- **Image accessibility**, by analysing the alternative text associated with images;
- **Link accessibility**, by identifying potentially inadequate or non-descriptive link text;
- **Text readability**, by evaluating the readability of the textual content of the webpage.

The user provides the URL of a webpage to be analysed. AccessClue retrieves its content, performs the supported accessibility checks, and presents the results through the web interface. The results include detected issues, category-specific scores, risk levels, an overall evaluation, and suggestions for improvement.

AccessClue is intended as a **preliminary analysis tool** rather than a complete accessibility audit or certification system.

## Use Cases

AccessClue is intended for users who want to obtain a quick initial assessment of selected accessibility aspects of a webpage. Potential users include website owners, developers, content creators, and other people interested in evaluating or improving web accessibility.

The main use case follows a simple workflow:

1. The user accesses the AccessClue web interface through a browser.
2. The user enters the URL of the webpage to be analysed.
3. AccessClue retrieves the target webpage.
4. The system analyses images, links, and textual content.
5. The system calculates the corresponding scores and risk levels.
6. The results and improvement suggestions are presented to the user.

Each analysis is initiated explicitly by the user and is performed on demand. The application therefore does not require continuous interaction or background processing.

## User Roles

AccessClue currently defines a single user role: the **user performing the accessibility analysis**.

All users have access to the same functionality. The application does not require user registration or authentication and does not define separate administrator or privileged roles.

## Data Management

The main input provided by the user is the URL of the webpage to be analysed. AccessClue uses this URL to retrieve the webpage content required for the analysis.

The current version does not require users to provide personal information and does not maintain user accounts, profiles, or a persistent history of previous analyses. Analysis data is processed as part of the request and used to generate the results presented to the user.

Consequently, persistent data storage is not required for the current functionality of the application.

