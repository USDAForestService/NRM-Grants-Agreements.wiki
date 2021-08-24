# Background

Automated checks in the CI pipeline are based off of the [QASP requirements and implementation plan][releases], as detailed in the [Release Engineering Process][releases].

Based on [ADR 2](https://github.com/USDAForestService/NRM-Grants-Agreements/discussions/375), we've decided to use the Forest Service Jenkins instance to host CI/CD Continuous Integration & Continuous Delivery.

# Access & Updates

Jenkins configuration is kept in a separate repository hosted by the Forest Service / USDA. Updates are almost always done in partnership with the Forest Service's Cloud Foundation team. To request support, [email Matt Reiss](mailto:matthew.reiss@usda.gov).

The repository is available on the FS/USDA GitHub Enterprise at [forest-service/CI-CD-Program][jenkins]. (🔒 This requires a USDA eAuth account and access to FS/USDA GitHub Enterprise, which can be requested from [Chaochung Tsai](mailto:chaochung.tsai@usda.gov)).

The Jenkinsfile references steps from the CI/CD Program's Step library.

# Checks

For each Pull Request (and each commit to an open Pull Request branch), the following steps and checks occur. All of the checks must pass for code to be merged into deployable branches (development, main).

### Main to do list:
- [ ] Ensure that Jenkins reports back to the GitHub Checks API, in order to prevent merging code until all checks pass.
- [ ] Figure out the Continuous Deployment strategy: do merges to `development` automatically deploy to the Forest Service AWS development environment? Are integration tests run on a staging environment? Are merges to `main` automatically deployed to production?

Step | Pass Criteria | Tool(s) Used | Jenkins | CircleCI | [Deliverable][releases]
:----|:--------------|:-------------|:-------:|:--------:|:-----------------------
Check out the current code | --- | Git | ✅ | ✅ | ---
Install dependencies for all parts of the technology stack | | NPM, pip (deprecated) | **To do** | ✅ | 5
Check code style | All TypeScript files in `src/` folders conform to Prettier style | Prettier | **To do** | ✅ | 3
Check code quality | All files pass the Quality Gate (TBD) | SonarQube | **To do** | **To do** | 9 (Non-QASP)
Check code security | No medium- or high-severity vulnerabilities detected | SonarQube, Bandit (deprecated) | **Partial** | ✅ | 7
Check dependency security vulnerabilities | No medium- or high-severity vulnerabilities detected | OWASP | **Partial** | **To do** | 7
Create the database | Successful creation | Django (deprecated) | **To do** | ✅ | 5
Run spec and code coverage for both API and frontend | All tests pass, >= 90% code covered by tests | Jasmine, pip (deprecated) | **To do** | **Partial** | 2
Run accessibility tests against a server contained in the isolated build | All tests pass | django (deprecated), pa11y | **To do** | **Partial** | 4

1. Tools marked (deprecated) are part of or support the Django/Python stack. For example, the database migration task is done in Django and must be transitioned to the Angular/Express/TypeScript stack.
2. Steps are ordered for fast failure: for example, we run static analysis checks (code style, quality, security) before longer steps like setting up the database and running integration tests.

[jenkins]: https://code.fs.usda.gov/forest-service/CI-CD-Program/tree/master/pipeline-configuration/NRM.Grants-Agreements
[releases]: https://github.com/USDAForestService/NRM-Grants-Agreements/wiki/Release-Engineering-Process#quality-assurance-surveillance-plan-qasp-and-implementation-details