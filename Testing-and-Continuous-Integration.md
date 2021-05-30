# Testing Tooling

| Type | Tool |
| ------------- | ------------- |
| Functional  | JUnit5 |
| Functional  | Mockito |
| Coverage| JaCoCo|
| Structural| SonarQube  |

# Continuous Integration
For continuous integration, we make use of GitHub Actions and set up the workflows as below. 

| GitHub Action| Workflow|
| ------------- | ------------- |
| Java with Gradle | Build and test with Gradle wrapper |
| Build and Deploy to GKE | Build a docker container, publish it to Google Container Registry, and deploy to GKE |
| SonarCloud Plugin| Build and test with gradle and scan with SonarQube  |

**Java with Gradle** workflow is used to build and test the module using Gradle wrapper and is triggered when commits are pushed to the develop branch for the corresponding subdirectory (i.e. browse-service or calculator-service). This workflow will only build and test each service individually when a change is made to them. 

**Build and Deploy to GKE** workflow is used when changes are pushed to the develop branch to the corresponding service module. It is also used for the main branch when a release is scheduled. 

**SonarCloud Plugin** workflow is triggered for the branches scan-browse-service and scan-calculator-service for SonarQube scanning.

# JaCoCo Test Coverage

| Service | JaCoCo Test Report |
| ------------- | ------------- |
| browse-service | [coverage](https://ningxie1991.github.io/AScout/bs-jacoco/index.html) |
| calculator-service |  |

# Quality Check by SonarQube

Code quality check is done by SonarQube integrated with GitHub CI actions.

| Service | SonarCloud Report |
| ------------- | ------------- |
| browse-service | [code quality report](https://sonarcloud.io/dashboard?branch=scan-browse-service&id=ningxie1991_ASE) |
| calculator-service | [code quality report](https://sonarcloud.io/dashboard?branch=scan-calculator-service&id=ningxie1991_ASE) |
