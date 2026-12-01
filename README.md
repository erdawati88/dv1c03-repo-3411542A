# DV1C03 Coursework Final - Jenkins Release Pipeline

## Project Overview
This project demonstrates a Jenkins release pipeline for Leadon Finance's Carbon Calculation Web Application (CCWA).

## Tools
GitHub, Jenkins, Docker, Ubuntu 24.04 and Apache2.

## Jenkins Pipeline
1. STG1-3411542A - Confirm release environment readiness.
2. STG2-3411542A - Deploy the Apache2 Docker container.
3. STG3-3411542A - Generate validation status messages for three scopes in parallel.
4. STG4-3411542A - Request manual Proceed or Abort approval.
5. STG5-3411542A - Prepare for the next release phase.

## Deployment
- Docker image: `ccwa-3411542a-temp-svr-image:latest`
- Application container: `CCWA-3411542A-appsvr`
- Application URL: `http://localhost:33100` (inside Ubuntu VM)

## Automation and Testing
- Jenkins retrieves `jenkinsfile-3411542A` from GitHub's `main` branch.
- Poll SCM: `H/3 * * * *` (approximately every 3 minutes).
- Proceed allows Stage 5 to execute.
- Abort stops the pipeline and skips Stage 5.
- Apache2 accessibility has been verified.

Note: The three scope branches generate validation status messages, not automated emission calculation tests.
