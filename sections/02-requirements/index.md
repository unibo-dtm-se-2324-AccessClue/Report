---
title: Requirements
has_children: false
nav_order: 3
---

# Requirements

## User stories

AccessClue is designed around a single main user role: a user who wants to perform a preliminary accessibility analysis of a webpage.

The following user stories describe the main interactions with the system.

### US1 — Analyse a webpage

As a user, I want to enter the URL of a webpage and request an accessibility analysis, so that I can identify potential accessibility issues.

### US2 — Identify image accessibility issues

As a user, I want to know whether the images on the analysed webpage have potentially inadequate alternative text, so that I can identify images that may require improvement.

### US3 — Identify link accessibility issues

As a user, I want to identify potentially non-descriptive or inadequate links, so that I can understand which links may be difficult to interpret.

### US4 — Evaluate text readability

As a user, I want to receive information about the readability of the webpage text, so that I can identify content that may be difficult to read.

### US5 — Understand the analysis results

As a user, I want the detected issues to be presented in a clear and organised way, so that I can easily understand the accessibility status of the analysed webpage.

### US6 — Receive improvement suggestions

As a user, I want to receive suggestions based on the detected issues, so that I can understand how the accessibility of the webpage could be improved.


## Requirements analysis

### Functional Requirements

#### FR1 — URL submission

The system shall allow the user to submit the URL of a webpage to be analysed.

**Acceptance criteria:**  
Given a valid and reachable webpage URL, the system shall accept the URL and start the accessibility analysis.

#### FR2 — Webpage retrieval

The system shall retrieve the content of the webpage specified by the user in order to perform the analysis.

**Acceptance criteria:**  
Given a valid and reachable URL, the system shall retrieve the webpage content required for the accessibility checks.

#### FR3 — Image analysis

The system shall analyse images contained in the webpage and identify potentially problematic alternative text.

The analysis shall consider cases such as missing, empty, excessively short, or generic alternative text.

**Acceptance criteria:**  
The system shall report the number of analysed images and identify the images matching the supported problematic alternative-text conditions.

#### FR4 — Link analysis

The system shall analyse links contained in the webpage and identify potentially inadequate link descriptions.

The analysis shall consider links without meaningful text and other supported non-descriptive link-text patterns.

**Acceptance criteria:**  
The system shall report the number of analysed links and identify links matching the supported problematic link-text conditions.

#### FR5 — Text readability analysis

The system shall analyse the readability of the textual content of the webpage.

**Acceptance criteria:**  
When sufficient textual content is available, the system shall return a readability evaluation based on the analysed text.

#### FR6 — Category evaluation

The system shall provide an evaluation for each analysed accessibility category.

**Acceptance criteria:**  
After a successful analysis, the system shall provide results for images, links, and text readability, including an indication of the detected level of accessibility risk.

#### FR7 — Overall evaluation

The system shall provide an overall evaluation derived from the individual accessibility categories.

**Acceptance criteria:**  
After a successful analysis, the system shall return an overall result based on the category-specific evaluations.

#### FR8 — Improvement suggestions

The system shall provide suggestions related to the accessibility issues detected during the analysis.

**Acceptance criteria:**  
When supported accessibility issues are detected, the analysis result shall contain corresponding suggestions for improvement.

#### FR9 — Results presentation

The system shall present the analysis results through a graphical web interface.

**Acceptance criteria:**  
After a successful analysis, the user shall be able to view the results without interacting directly with the backend or reading raw API data.


### Non-functional Requirements

#### NFR1 — Usability

The application shall provide a simple interaction flow that allows users to perform an analysis without requiring knowledge of the internal implementation.

**Acceptance criteria:**  
A user shall be able to initiate an analysis by providing a URL through the graphical interface.

#### NFR2 — Performance

The system should provide the result of an analysis within a reasonable response time under normal operating conditions.

**Acceptance criteria:**  
For a reachable webpage that responds within the application's request timeout, the system shall complete the analysis without requiring additional user interaction.

#### NFR3 — Compatibility

The user interface shall be accessible through modern web browsers.

**Acceptance criteria:**  
The main workflow — URL submission and result visualization — shall function through a supported modern browser.

#### NFR4 — Maintainability

The software shall keep the main analysis, scoring, suggestion-generation, API, and user-interface responsibilities separated.

**Acceptance criteria:**  
Changes to one of the main analysis responsibilities should not require rewriting the entire application.

#### NFR5 — Data minimisation

The application shall not require user registration or persistent user profiles to perform an analysis.

**Acceptance criteria:**  
A user shall be able to use the core analysis functionality without creating an account or providing personal profile information.

