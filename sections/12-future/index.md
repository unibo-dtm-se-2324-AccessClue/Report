---
title: Future work
has_children: false
nav_order: 13
---

# Known Issues and Future Work

The current version of AccessClue implements its intended core functionality: retrieving a webpage, analysing selected accessibility-related aspects, and presenting the results and improvement suggestions to the user.

However, the application has several limitations that provide opportunities for future development.

## Known Issues and Limitations

### Limited Scope of Accessibility Analysis

AccessClue currently focuses on three areas: **image alternative text, link descriptions, and text readability**.

These checks represent only a subset of the aspects involved in web accessibility. Other important elements, such as keyboard navigation, colour contrast, form accessibility, heading structure, ARIA attributes, multimedia alternatives, and focus management, are not currently evaluated.

For this reason, AccessClue should be considered a preliminary analysis tool rather than a complete accessibility auditing or compliance-certification solution.

### Limitations of Automated Analysis

Some accessibility problems require human interpretation and cannot be reliably identified through automated HTML analysis alone.

For example, AccessClue can detect whether alternative text is missing or appears inadequate according to its implemented rules, but it cannot always determine whether a description accurately communicates the meaning of an image in its specific context.

### Dependence on External Webpages

The analysis depends on AccessClue being able to retrieve the webpage submitted by the user.

A webpage that is unavailable, blocks automated requests, requires authentication, or depends heavily on dynamically generated content may not be analysed completely.

### Lack of Automated Testing

The current version does not include a dedicated automated testing suite. Testing has primarily been performed manually during development.

This makes regression detection more difficult when modifying or extending the application.

### Local Deployment

AccessClue is currently designed to be executed locally and is not deployed as a publicly available production service.

As a result, users need access to a running instance of the application before they can use the web interface.

## Future Work

### Additional Accessibility Checks

The analysis could be expanded to cover additional accessibility aspects, including:

- colour contrast;
- heading hierarchy;
- form labels and accessible form controls;
- keyboard accessibility;
- ARIA attributes;
- multimedia alternatives;
- page language information;
- additional structural accessibility checks.

This would provide users with a broader preliminary assessment of webpage accessibility.

### Automated Testing

A future version should introduce automated **unit, integration, and system tests**.

Unit tests could verify the individual analysis and scoring functions, while integration and system tests could validate the complete workflow from URL submission to result generation.

Automated tests could also be integrated into GitHub Actions to execute whenever changes are pushed to the repository.

### Public Deployment

AccessClue could be deployed to a remote server and made accessible through a public URL.

A production deployment could also be combined with a continuous deployment workflow, allowing validated versions of the application to be deployed automatically.

### Analysis History

A future version could optionally allow users to save previous analyses and compare the accessibility results of a webpage over time.

Implementing this functionality would require persistent storage and appropriate consideration of data management and privacy.

### Improved Analysis and Suggestions

The existing analysis rules and scoring mechanisms could be refined as the application evolves. Additional contextual information could be considered when evaluating detected issues, and improvement suggestions could become more detailed and specific to the analysed content.

## Conclusion

AccessClue provides a functional foundation for preliminary automated web accessibility analysis. Future development could expand both the range and depth of the accessibility checks while improving testing, deployment, and usability.

The modular organisation of the current application provides a basis for introducing these improvements incrementally without changing the fundamental purpose of the system.
