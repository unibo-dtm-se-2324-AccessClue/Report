---
title: User guide
has_children: false
nav_order: 10
---

# User Guide

AccessClue provides a web interface for performing a preliminary accessibility analysis of a webpage. This guide explains how to use the application and interpret its results.

The guide assumes that AccessClue has already been installed and started according to the instructions provided in the Deployment section.

## Starting an Analysis

To analyse a webpage, follow these steps:

1. Open AccessClue in a web browser at `http://127.0.0.1:8000`.

2. Enter the complete URL of the webpage to be analysed in the URL input field (for example, `https://example.com`).

3. Click the analysis button to start the process.

4. Wait for AccessClue to retrieve the webpage and perform its accessibility checks.

5. Review the results displayed directly in the web interface.

![AccessClue initial interface](../../pictures/accessclue-home.png)

The submitted webpage must be publicly reachable through the Internet for AccessClue to retrieve and analyse its content.

If the webpage cannot be retrieved, the analysis may not be completed successfully.

## Understanding the Results

Once the analysis is completed, AccessClue displays the results for three accessibility categories:

- **Images:** identifies potential accessibility problems related to alternative text, such as missing, empty, or inadequate descriptions.

- **Links:** evaluates whether hyperlinks use meaningful and descriptive link text.

- **Text Readability:** evaluates the readability of textual content using the Gulpease readability index, which is designed for Italian text.

Each category includes a numerical evaluation and an associated risk level, allowing users to identify areas that may require improvement.

AccessClue also provides an **overall accessibility evaluation**, combining the results of the three categories into a single assessment.

![AccessClue analysis results](../../pictures/accessclue-results.png)

## Risk Levels and Scores

AccessClue presents numerical scores, risk levels, and an overall grade to help users interpret the analysis.

### Category Scores

Each accessibility category receives a numerical score reflecting the results of its analysis.

Each category score summarises the results of the corresponding accessibility checks and should be interpreted together with its associated risk level.

### Overall Score

The overall accessibility score is displayed on a scale from **0 to 100**, for example:

`Overall Score: 35/100`

The overall score combines the three category evaluations using the following weights:

| Category | Weight |
| --- | --- |
| Images | 35% |
| Links | 25% |
| Text Readability | 40% |

A higher overall score indicates a more favourable preliminary accessibility evaluation.

### Overall Grade

In addition to the numerical score, AccessClue assigns an overall grade ranging from **A to F**.

The grade provides a simplified summary of the accessibility evaluation, with higher grades representing more favourable results.

### Risk Levels

Risk levels indicate the severity of the potential accessibility concerns identified during the analysis.

The application classifies risk using three levels:

- **Low:** relatively few accessibility concerns have been identified.
- **Medium:** some potential accessibility problems require attention.
- **High:** significant potential accessibility concerns have been identified.

These indicators help users understand which accessibility categories may require further investigation.

## Improvement Suggestions

Based on the issues identified during the analysis, AccessClue generates recommendations intended to help users improve the accessibility of their webpages.

Suggestions may include:

- Adding meaningful alternative text to images that require descriptions.
- Replacing generic or non-descriptive hyperlink text with more informative labels.
- Simplifying complex sentences or improving textual readability.

Where applicable, suggestions may also reference relevant Web Content Accessibility Guidelines (WCAG) principles or success criteria.

The recommendations are intended as guidance and should be evaluated in the context of the analysed webpage.

## Limitations

AccessClue provides a **preliminary automated accessibility analysis** and is intended to identify common potential accessibility problems.

The application focuses on three specific aspects of accessibility: image alternative text, hyperlink descriptions, and textual readability.

It does not evaluate every accessibility requirement or perform a complete WCAG conformance assessment.

Furthermore, automated checks cannot always determine whether an element is accessible in its specific context. Some findings may require manual verification.

The readability evaluation is based on the Gulpease index and is particularly relevant to Italian-language content.

Therefore, AccessClue's scores, grades, risk levels, and recommendations should be interpreted as preliminary indicators rather than definitive measures of accessibility compliance.

A comprehensive accessibility assessment may require additional automated tools, manual inspection, and testing with assistive technologies.
