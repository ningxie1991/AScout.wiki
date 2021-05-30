# Testing Tooling

| Type | Tool |
| ------------- | ------------- |
| Functional  | JUnit5 |
| Functional  | Mockito |
| Coverage| JaCoCo|
| Structural| SonarQube  |

# Continuous Integration
| GitHub Action| Workflow|
| ------------- | ------------- |
| Java with Gradle | Build and test with gradle wrapper |
| Build and Deploy to GKE | Build a docker container, publish it to Google Container Registry, and deploy to GKE |
| SonarCloud Plugin| Build and test with gradle and scan with SonarQube  |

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
