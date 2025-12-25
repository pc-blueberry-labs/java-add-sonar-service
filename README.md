# Java Add Sonar Service

A simple Java Spring Boot service created for testing Tekton Pipeline Manager agent's ability to add SonarQube analysis to existing pipelines.

## Overview

This service is a minimal Java application that:
- Provides a `/` endpoint returning a simple message
- Provides a `/health` endpoint for health checks
- Is containerized using Docker with multi-stage build
- Has an EXISTING working pipeline (agent will modify it to add Sonar)

## Purpose

This repository is used to test the Tekton Pipeline Manager agent's ability to:
1. Parse existing Java pipeline configuration
2. Add SonarQube analysis task with sonar-scanner-cli image
3. Add required parameters (sonar-host-url, sonar-project-key) to spec.params
4. Insert task after git-checkout and before buildkit
5. Update task dependencies correctly
6. Submit a pull request documenting the changes

## Test Case

This service supports test case `550e8400-e29b-41d4-a716-446655440014` in the Tekton Pipeline Manager smoke tests:
- **Test**: Add Sonar Analysis to Java Pipeline
- **Expected**: Agent adds sonar-analysis task, parameters, updates dependencies, and submits PR

## Local Development

### Prerequisites

- Java 17 or higher
- Maven 3.9+

### Running Locally

```bash
# Build the application
mvn clean package

# Run the JAR
java -jar target/java-add-sonar-service-1.0.0.jar
```

The server will start on port 8080.

### Testing Endpoints

```bash
# Root endpoint
curl http://localhost:8080/

# Health check
curl http://localhost:8080/health
```

## Docker

### Build

```bash
docker build -t java-add-sonar-service .
```

### Run

```bash
docker run -p 8080:8080 java-add-sonar-service
```

## Pipeline

This service has a working Tekton pipeline at `.planton/pipeline.yaml` with:
- git-checkout task
- buildkit task (for image building)
- kustomize-build task (for manifest generation)

The agent will modify this pipeline to add SonarQube analysis.

## Planton Cloud Integration

This service is onboarded to Planton Cloud under the `blueberry-labs` organization:
- Pipeline provider: Self-managed
- Image build: Dockerfile
- Deployments: Disabled (build-only)
- **Pipeline status**: Has working pipeline (ready for modification)

## License

MIT

