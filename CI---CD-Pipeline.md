# Overview

Based on [ADR 2](https://github.com/USDAForestService/NRM-Grants-Agreements/discussions/375), we've decided to use the Forest Service Jenkins instance to host CI/CD Continuous Integration & Continuous Delivery.

Automated checks in the CI pipeline are based off of the [QASP requirements and implementation plan][releases], as detailed in the [Release Engineering Process][releases].

Jenkins configuration is available on the FS/USDA GitHub Enterprise at [forest-service/CI-CD-Program][jenkins] (🔒 requires partial USDA onboarding).

# Each Release

During each release, the following steps occur. (Parentheses) surround the current implementation status on CircleCI and Jenkins.

Step | Jenkins | CircleCI
:----|:--------|:--------
Check out the current code | Done | Done
Install dependencies for all parts of the technology stack | To do | Done
Step | To do | Done
Step | To do | Done

[jenkins]: https://code.fs.usda.gov/forest-service/CI-CD-Program/tree/master/pipeline-configuration/NRM.Grants-Agreements
[releases]: https://github.com/USDAForestService/NRM-Grants-Agreements/wiki/Release-Engineering-Process#quality-assurance-surveillance-plan-qasp-and-implementation-details