# Background

Automated checks in the CI pipeline are based off of the [QASP requirements and implementation plan][releases], as detailed in the [Release Engineering Process][releases].

Based on [ADR 2](https://github.com/USDAForestService/NRM-Grants-Agreements/discussions/375), we've decided to use the Forest Service Jenkins instance to host CI/CD Continuous Integration & Continuous Delivery.

A diagram for the CI/CD and deployment process is available on Mural: [CI/CD Pipeline](https://app.mural.co/t/gsa6/m/gsa6/1629906349964/c1622d2c54103bf1472dbb660e0099af71ef55a1?sender=u4f47cdf98671301519091262).

# Access & Updates

Jenkins configuration is kept in a separate repository hosted by the Forest Service / USDA. Updates are almost always done in partnership with the Forest Service's Cloud Foundation team. To request support, [email Matt Reiss](mailto:matthew.reiss@usda.gov).

The repository is available on the FS/USDA GitHub Enterprise at [forest-service/CI-CD-Program][jenkins]. (🔒 This requires a USDA eAuth account and access to FS/USDA GitHub Enterprise, which can be requested from [Chaochung Tsai](mailto:chaochung.tsai@usda.gov)).

The Jenkinsfile references steps from the CI/CD Program's Step library.

# Checks

For each Pull Request (and each commit to an open Pull Request branch), the following steps and checks occur. All of the checks must pass for code to be merged into deployable branches (development, main).

### Main to do list:
- [ ] Ensure that Jenkins reports back to the GitHub Checks API, in order to prevent merging code until all checks pass.
- [ ] Set up a GitHub integration with Teams for notification purposes.
- [ ] Figure out the Continuous Deployment strategy: do merges to `development` automatically deploy to the Forest Service AWS development environment? Are integration tests run on a staging environment? Are merges to `main` automatically deployed to production?

Step | Pass Criteria | Implementation | Tool(s) Used | Jenkins Status | [Deliverable][releases]
:----|:--------------|:---------------|:-------------|:-------:|:-----------------------
Check out the current code (pushed branch) | --- | --- | Git | ✅ | ---
Install dependencies for all parts of the technology stack | --- | `npm install` in api & frontend | NPM | **To do** | 5
Check code style | All TypeScript files in `src/` folders conform to Prettier style | `npx prettier --check api/src/**/.ts && npx prettier --check frontend/src/**/.ts` | Prettier | **To do** | 3
Check code quality | All files pass the Quality Gate (TBD) | **To do**: Set up to have a Quality Gate (What's the standard? B grade and higher?) | SonarQube | **To do** | 9 (Non-QASP)
Check code security | No medium- or high-severity vulnerabilities detected | **To do**: Run security analysis on code, both api and frontend | SonarQube | **Partial** | 7
Check dependency security vulnerabilities | No medium- or high-severity vulnerabilities detected | **To document** | OWASP | **Partial** | 7
Create the database | Successful creation | **To do**: Figure out how to migrate using TypeScript/bash | **To do** | **To do** | 5
Run spec and code coverage for both API and frontend | All tests pass, >= 90% code covered by tests | `npm run test` in api & frontend, using Docker Compose; need to figure out how to check coverage of Jasmine tests | Jasmine, Docker Compose | **To do** | 2
Run accessibility tests against a server contained in the isolated build | All tests pass | `pa11y-ci` in project root, running against a config file in git | pa11y | **To do** | 4

1. Steps should be ordered for fast failure: for example, we run static analysis checks (code style, quality, security) before longer steps like setting up the database and running integration tests.
2. Jenkins Status indicates whether a check is implemented in Jenkins.
    - **To do**: hasn't been added.
    - **Partial**: may have been added but incomplete, or doesn't block merging via GitHub Checks API.
    - ✅: Added, complete, and blocks merging via GitHub Checks API.

[jenkins]: https://code.fs.usda.gov/forest-service/CI-CD-Program/tree/master/pipeline-configuration/NRM.Grants-Agreements
[releases]: https://github.com/USDAForestService/NRM-Grants-Agreements/wiki/Release-Engineering-Process#quality-assurance-surveillance-plan-qasp-and-implementation-details