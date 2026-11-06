---
title: Release
has_children: false
nav_order: 7
---

# Release

This section describes the artefacts produced by AccessClue, how they are distributed, and the licensing and versioning strategy adopted for the project.

## Release Artefacts

AccessClue is a web application consisting of two main components:

- **Backend:** a Python application developed using FastAPI, responsible for webpage retrieval, accessibility analysis, scoring, and improvement suggestions.
- **Frontend:** a web interface developed using HTML, CSS, and JavaScript, allowing users to submit webpage URLs and visualise the analysis results.

Although these components have different responsibilities, they are maintained together and form a single application. Therefore, AccessClue is treated as **one software artefact** for distribution and versioning purposes.

The current project does not generate separate executable files, Python packages, NPM packages, or Docker images.

### Distribution Repository

The AccessClue source code is made available through the GitHub `Artifact` repository:

https://github.com/unibo-dtm-se-2324-AccessClue/Artifact

GitHub was selected because it provides version control, collaborative development, source-code distribution, and support for future versioned releases.

A dedicated package registry, such as PyPI, NPM, or Docker Hub, is not required for the current project. AccessClue is not developed as a reusable software library, and the application has not been containerised.

The project documentation is maintained separately in the `Report` repository.

### Release Procedure

The current source-code distribution process is manual.

Application changes are developed locally, verified, committed, and pushed to the `main` branch of the `Artifact` repository.

The following commands are used to publish changes:

```bash
git add .
git commit -m "Describe the changes"
git push origin main
```

These commands update the repository but do not automatically create a formal versioned release.

Users can obtain the application by cloning the repository:

```bash
git clone https://github.com/unibo-dtm-se-2324-AccessClue/Artifact.git
cd Artifact
```

Alternatively, the source code can be downloaded as a ZIP archive directly from GitHub.

After obtaining the source code, users can install the required dependencies and run the application locally, following the instructions provided in the Deployment section.

No automated packaging or release-publication pipeline is currently configured.

## Choice of the License

The licensing strategy determines the conditions under which AccessClue can be used, modified, and redistributed.

### License for the Artefact

The **MIT License** is proposed for the AccessClue application.

MIT is a permissive open-source license that allows software to be used, modified, and redistributed, including for commercial purposes, provided that the required copyright and license notices are preserved.

This license is suitable for AccessClue because the project was developed in an educational context and may be useful as a starting point for further development or experimentation.

Since the frontend and backend are distributed together as a single application, a common license is preferable to separate licenses for each component.

### License for the Source Code

The MIT License is also proposed for the source code contained in the `Artifact` repository.

Using the same license for the application and its source code provides a consistent licensing policy and simplifies redistribution.

The license would be formally applied by adding a `LICENSE` file containing the MIT License text and the appropriate copyright information to the repository.

Until this step is completed, the MIT License should be considered a proposed licensing choice rather than an already implemented repository policy.

The licenses of the third-party dependencies should also be reviewed to ensure compatibility with the selected distribution model.

## Choice of the Versioning Schema

### Semantic Versioning

**Semantic Versioning (SemVer)** is proposed as the versioning strategy for future formal releases of AccessClue.

Semantic Versioning follows the structure:

`MAJOR.MINOR.PATCH`

Each component communicates the type of change introduced in a new version:

- **MAJOR:** incremented when incompatible changes are introduced, such as modifications that break existing API compatibility.
- **MINOR:** incremented when new backward-compatible functionality is introduced.
- **PATCH:** incremented when backward-compatible bug fixes are implemented.

For example:

| Version | Description |
| --- | --- |
| `1.0.0` | First stable release of AccessClue |
| `1.1.0` | Introduction of an additional accessibility analysis feature |
| `1.1.1` | Correction of an existing analysis bug |
| `2.0.0` | Introduction of incompatible changes to the application's public API |

Semantic Versioning was selected as a proposed strategy because it provides a clear and widely recognised way to communicate the significance of software changes.

### Version Alignment

AccessClue produces one application artefact, consisting of a frontend and backend maintained in the same repository.

For this reason, the entire application would share a single version number.

Independent versioning of the frontend and backend is not necessary for the current architecture, since the two components are developed and distributed together.

### Creating a New Version

A new version should be created when the application introduces new functionality, fixes existing defects, or makes changes that affect compatibility.

The proposed release process consists of the following steps:

1. Complete the planned changes to the application.
2. Execute the available validation tests.
3. Update the relevant documentation.
4. Integrate the validated changes into the `main` branch.
5. Assign a new version number according to Semantic Versioning.
6. Create and push a Git tag.
7. Publish a GitHub Release with the corresponding release notes.

For example, the first stable release could be identified using the tag `v1.0.0`.

The following commands would create and publish this tag:

```bash
git checkout main
git pull origin main
git tag -a v1.0.0 -m "AccessClue version 1.0.0"
git push origin v1.0.0
```

A GitHub Release could then be created manually:

1. Open the `Artifact` repository on GitHub.
2. Navigate to the **Releases** section.
3. Select **Draft a new release**.
4. Choose the `v1.0.0` tag.
5. Enter the release title and a description of the changes.
6. Publish the release.

GitHub would automatically provide downloadable source-code archives associated with the selected tag.

### Release Branches

For larger releases requiring additional verification, a dedicated release branch could be created before publishing the final version.

For example:

```bash
git checkout main
git pull origin main
git checkout -b release/v1.0.0
git push -u origin release/v1.0.0
```

The release branch would allow final corrections and validation to be performed separately from ongoing development.

After validation, the release branch could be merged into `main`, and the final release commit could be tagged.

For the current AccessClue project, a dedicated release branch is not required because the application is relatively small and the development workflow is simple.

## Current Release Status

The AccessClue application is available as source code through the GitHub `Artifact` repository.

The implemented functionalities have been validated through 12 manual acceptance tests, all of which passed under the tested conditions.

The current distribution process is manual and does not include automated packaging, version tagging, or release publication.

Formal adoption of the MIT License, Semantic Versioning, and GitHub Releases would provide a more structured release process for future versions.

The existing GitHub repository and version-control workflow provide the necessary foundation for introducing these practices without significant changes to the application's architecture.

