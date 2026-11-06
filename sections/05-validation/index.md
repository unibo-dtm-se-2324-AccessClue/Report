---
title: Validation
has_children: false
nav_order: 6
---

# Validation

This section describes how AccessClue was validated against the requirements defined during the requirements analysis. The validation focused on verifying the main functionalities of the application through manual testing and documenting the results obtained.

## Testing Approach

The current version of AccessClue was validated primarily through **manual functional and acceptance testing**.

During development, the application was executed locally and its main workflow was tested through the graphical web interface. Different webpage URLs were submitted, and the resulting analyses were inspected to verify that the application could retrieve webpage content, analyse images and links, evaluate text readability, calculate scores and risk levels, generate improvement suggestions, and display the results correctly.

The application was tested using publicly accessible webpages, including `https://example.com`, `https://www.wikipedia.org`, and `https://it.wikipedia.org/wiki/Bologna`.

Testing was performed with the FastAPI backend running locally through Uvicorn and the frontend accessed through a web browser at `http://127.0.0.1:8000`.

A Test-Driven Development (TDD) approach was not adopted. The current version of the project does not include a dedicated automated testing framework such as `pytest` or `unittest`.

The validation therefore distinguishes between automated testing, which was not implemented, and the manual acceptance tests performed on the complete application.

## Testing (Automated)

### Unit Testing

A dedicated automated unit-test suite was not implemented in the current version of AccessClue.

The individual analysis functions were evaluated indirectly during development through execution of the application and inspection of their results, but these checks were not formalised as automated unit tests.

Consequently, an automated unit-test success rate and code-coverage percentage cannot be reported.

Introducing automated unit tests would be an important future improvement, particularly for image analysis, link analysis, readability evaluation, scoring, and suggestion generation.

### Integration Testing

No dedicated automated integration-test suite was implemented.

The interaction between the frontend, API, webpage analyser, scoring logic, and suggestion-generation logic was instead verified through manual execution of the complete application.

No automated integration-testing mechanisms, such as mocks or test doubles, were used.

### System Testing

No automated end-to-end system-testing framework was implemented in the current version.

System-level behaviour was validated manually by running the application and executing the complete workflow from URL submission to result visualisation.

The manual acceptance tests described in the following section therefore provide the main system-level validation of the implemented requirements.

## Acceptance Tests (Manual)

Manual acceptance testing was performed through the AccessClue graphical web interface.

The tests focused on the main functional and non-functional requirements and were carried out by executing the application locally, submitting webpage URLs, and inspecting the corresponding results.

A total of **12 manual acceptance tests** were performed. All 12 tests passed according to their defined acceptance criteria.

| Test | Related Requirements | Procedure | Expected Result | Result |
| --- | --- | --- | --- | --- |
| **AT1 – URL Submission** | FR1 | Enter `https://example.com` and start the analysis. | The application accepts the URL and starts processing it. | **PASS** |
| **AT2 – Webpage Retrieval** | FR2 | Submit a reachable webpage URL and complete the analysis. | The application retrieves the webpage content and produces the analysis results. | **PASS** |
| **AT3 – Image Analysis** | FR3 | Analyse `https://www.wikipedia.org` and inspect the image-analysis results. | Images are detected and their accessibility evaluations are displayed. | **PASS** |
| **AT4 – Link Analysis** | FR4 | Analyse `https://www.wikipedia.org` and inspect the link-analysis results. | Hyperlinks are detected and their accessibility evaluations are displayed. | **PASS** |
| **AT5 – Readability Analysis** | FR5 | Analyse `https://it.wikipedia.org/wiki/Bologna`. | A numerical readability evaluation and corresponding risk level are displayed. | **PASS** |
| **AT6 – Category Evaluation** | FR6 | Inspect the results of a completed analysis. | Images, links, and readability each have a separate score and risk level. | **PASS** |
| **AT7 – Overall Evaluation** | FR7 | Inspect the overall results of a completed analysis. | An overall numerical score, grade (A–F), and risk level are displayed. | **PASS** |
| **AT8 – Improvement Suggestions** | FR8 | Analyse a webpage with detected accessibility issues and inspect the recommendations. | Relevant improvement suggestions are displayed for the detected issues. | **PASS** |
| **AT9 – Results Presentation** | FR9 | Inspect the completed analysis through the graphical interface. | Category evaluations, overall results, and suggestions are presented without requiring access to raw API data. | **PASS** |
| **AT10 – Core Workflow Usability** | NFR1 | Perform a complete analysis through the browser without interacting with the source code or terminal. | The analysis can be initiated and completed through the graphical interface without technical knowledge. | **PASS** |
| **AT11 – Browser Compatibility** | NFR3 | Open AccessClue in Safari and a second modern browser and perform the main workflow. | The interface, URL submission, and result visualisation work correctly in both browsers. | **PASS** |
| **AT12 – No Account Required** | NFR5 | Open AccessClue in a private browsing window and complete an analysis. | The application works without registration, login, or submission of personal information. | **PASS** |

### Acceptance Test Results

All 12 manual acceptance tests were completed successfully.

| Metric | Result |
| --- | --- |
| Total acceptance tests | 12 |
| Passed | 12 |
| Failed | 0 |
| **Acceptance-test pass rate** | **100%** |

The tests confirmed that AccessClue can accept webpage URLs, retrieve and analyse webpage content, evaluate the supported accessibility categories, calculate and display scores and risk levels, and provide improvement suggestions.

The complete workflow was also successfully executed through the graphical interface without requiring a user account or direct interaction with the application's internal implementation.

Browser compatibility was verified through successful execution of the main workflow in Safari and a second modern browser.

The reported 100% pass rate refers exclusively to the 12 manual acceptance tests performed. It does not represent automated code coverage or guarantee that the application is free from defects.

### Testing Limitations

Although the manual acceptance tests were successful, the current validation has several limitations.

First, the project does not include automated unit, integration, or end-to-end tests. Consequently, the tests must be repeated manually after changes to the application, and automated regression detection is not available.

Second, the acceptance tests primarily verified that the implemented functionalities operate correctly through the graphical interface. Individual detection rules, such as identifying specific missing or inadequate alternative-text attributes, were not systematically verified against controlled test cases with predefined expected outputs.

Similarly, the numerical correctness of the readability formula, category scores, and overall weighted evaluation was not independently verified through dedicated calculation tests. The acceptance tests confirmed that these evaluations were generated and displayed.

Third, browser compatibility was tested in two modern browsers, but not across all browsers, operating systems, and device types.

Finally, AccessClue performs a limited set of automated accessibility checks. Successful application testing does not imply that the analysed webpages comply with all Web Content Accessibility Guidelines (WCAG) requirements.

Future validation activities could include automated unit and integration tests, controlled HTML test cases, independent verification of scoring calculations, and broader browser compatibility testing.

The results obtained nevertheless provide evidence that the main implemented functionalities operate correctly under the conditions covered by the manual acceptance tests.

