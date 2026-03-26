# MDDOAI CI/CD Pipeline Documentation

Our continuous integration and continuous deployment (CI/CD) pipeline is fully automated using GitHub Actions. It is designed to ensure that every change to the Java application is built, tested, and validated in a production-like Docker environment before release.

## What to Expect
When a developer pushes code or opens a Pull Request, the pipeline automatically runs through the following stages:

1. **Gradle Build:** Compiles the Java project and builds the distribution files.
2. **Docker Build:** Packages the compiled application into a Docker image and tags it with the current version.
3. **Automated Testing:** Runs three separate test suites using the Gradle container:
   * Unit Tests
   * Integration Tests
   * End-to-End (E2E) Tests
4. **CLI Check (Native Docker Validation):** This is our core validation step. It runs the newly built Docker image natively (avoiding Docker-in-Docker issues), mounts our test directories via read/write volumes, and feeds it a sample `.swarch` model. It then runs a script to strictly verify that the correct `.gitlab-ci.yml` artifact was successfully generated in the output folder.
5. **Coverage & Deployment:** Generates a Jacoco code coverage report (deployed to GitHub Pages) and pushes the final, validated Docker image to the GitHub Container Registry (GHCR).

## Coverage Threshold:
To change the minimum passing grade for test coverage, update the minimum value inside the jacocoTestCoverageVerification block at the bottom of the main/build.gradle file. Threshold is set at 50%. And Overall coverage report comes at 58%.
* **File Location:** [`main/build.gradle`](https://github.com/modeldrivendevopsai/mddoai/blob/main/main/build.gradle)

## Coverage reports
- [E2E](https://modeldrivendevopsai.github.io/mddoai/e2eJacocoTestReport/html/)
- [Integration](https://modeldrivendevopsai.github.io/mddoai/integrationJacocoTestReport/html/)
- [Unit](https://modeldrivendevopsai.github.io/mddoai/unitJacocoTestReport/html/)
- [Overall](https://modeldrivendevopsai.github.io/mddoai/test/html/index.html)

## Quick Links
**[View the Live CI/CD Pipeline Here](https://github.com/modeldrivendevopsai/mddoai/actions)**