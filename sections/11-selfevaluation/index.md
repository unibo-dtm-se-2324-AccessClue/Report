---
title: Self-evaluation
has_children: false
nav_order: 12
---

# Self-evaluation

- # Self-evaluation

## Hanna Oprea

### Role and Contribution

My main responsibility in the AccessClue project was the **development of the software artifact**.

I worked on the implementation of the application, including both the backend and the web interface. My work covered the main accessibility-analysis functionality, including the analysis of image alternative text, link descriptions, and text readability, as well as the scoring system and the generation of improvement suggestions.

I was also responsible for integrating the different parts of the application and ensuring that the user could submit a webpage URL and receive the corresponding analysis through the graphical interface. I managed the final version of the Artifact repository and verified that the complete application could be correctly executed.

### Strengths

From my perspective, one of the main strengths of AccessClue is its simplicity. The application transforms several accessibility-related checks into a single workflow in which the user only needs to provide a webpage URL.

Another strength is the separation of the main backend responsibilities into analysis, scoring, and suggestion generation. This makes the project easier to understand and provides a good basis for future extensions.

The application also provides more than a simple list of detected problems: scores, risk levels, and suggestions help make the results easier for the user to interpret.

### Weaknesses and Possible Improvements

The main limitation of the current implementation is that it analyses only a subset of the aspects involved in web accessibility. Images, links, and text readability are useful indicators, but they are not sufficient to provide a complete accessibility assessment.

Another weakness is the lack of an automated testing suite. During development I checked the behaviour of the application informally while implementing each feature, but these checks were not formalised as automated unit and integration tests. Introducing them would make the software more reliable and simplify future modifications.

The application is also currently intended primarily for local execution and does not provide persistent analysis history, user accounts, or a production deployment. These aspects could be considered in future versions depending on the intended scope of the application.

Overall, developing AccessClue allowed me to apply software engineering concepts to a complete working application, from the implementation of the analysis logic to the integration of the backend and frontend.

---

## Isabella Soru

### Role and Contribution

My main responsibilities in the AccessClue project were the **project report and documentation** and the **testing and validation of the application**.

For the documentation, I organised and documented the project according to the structure required by the course. This involved describing the project concept and requirements, documenting its design and development choices, and explaining the validation, deployment, CI/CD, user, and developer aspects of the application. I was also responsible for maintaining the Report repository and ensuring that the documentation followed the structure and conventions of the course template.

For the testing phase, I defined the manual acceptance tests (AT1–AT12) starting from the functional and non-functional requirements, so that each test is traceable to the requirement it verifies. I then ran these tests on the complete application through the graphical interface, using different webpage URLs, and recorded the outcome of each test. I also reported the problems I found so that they could be addressed in the application.

Preparing the report and validating the system required analysing the implemented application and translating its technical characteristics into clear documentation that describes both the user perspective and the developer perspective.

### Strengths

From my perspective, one of the strengths of the project is that it addresses a concrete problem through a focused and understandable application. The limited scope makes the purpose of AccessClue clear while still covering different aspects of web accessibility.

Another strength is the organisation of the application into components with distinct responsibilities. This made it possible to document the architecture and development choices clearly and consistently, and to test each requirement through a clear, reproducible procedure.

The project documentation also provides a structured description of the complete software lifecycle, from the initial concept and requirements to validation, deployment, and usage. The link between requirements and acceptance tests makes it easy to check that every requirement has been verified.

### Weaknesses and Possible Improvements

One limitation is that the validation I carried out is based on manual testing rather than a structured automated test suite. Manual tests are harder to repeat and make it more difficult to detect regressions when the application changes. Introducing automated unit, integration, and system tests would provide stronger evidence that the requirements continue to be satisfied as the project evolves.

The scope of the accessibility analysis could also be extended. A future version could include additional accessibility checks and provide a more comprehensive analysis of webpages, with a correspondingly wider set of tests.

Finally, the current deployment approach is relatively simple and focused on local execution. A publicly deployed version could make the application easier for end users to access and would allow the deployment and CI/CD processes to be further developed, for example by running automated tests on every change.

Overall, working on the documentation and on testing gave me the opportunity to analyse the project from a software engineering perspective and to see how its requirements, design decisions, implementation, and validation relate to one another.

### Use of AI Tools

During the development of AccessClue, generative AI tools, including Claude, were used as supporting resources for understanding technical concepts, troubleshooting implementation issues, and assisting with the preparation and revision of project documentation.

AI-generated suggestions and explanations were reviewed and adapted to the specific requirements of the project. The team remained responsible for the implementation, testing, technical decisions, and final content of the submitted work.