# EventSphere Deployment Playbook

### 1. Overview
This document outlines the deployment architecture, philosophy, and operational procedures for EventSphere, a web-based event booking platform. The platform is built using a modern stack comprising .NET 8, Docker containerization, and automated CI/CD pipelines. The purpose of this playbook is to ensure repeatable, reliable, and secure releases with minimal downtime.

### 2. Deployment Philosophy
To maintain system stability and engineering velocity, the EventSphere platform adheres to the following core tenets:

* Test Before Release: No code enters the production pipeline without passing mandatory automated unit and integration tests.

* Automation Over Intuition: Manual intervention in compilation, packaging, and deployment is eliminated to prevent human error.

* Idempotent & Reversible: Every deployment must be constructed in a way that allows it to be safely executed multiple times or rolled back cleanly to a previous state without data corruption.

### 3. Environments
EventSphere utilizes two isolated environments to balance rapid development with production stability:
Environment,Purpose,Target Audience,Trigger Mechanism
1. Development (dev),"Feature validation, integration testing, and debugging.",Internal Developers & QA,Automatic on pull request / branch commits.
2. Production (prod),Live system handling real user bookings and transactions.,End Users,Automatic upon successful merge to the main branch.

### 4. CI/CD Pipeline
The EventSphere lifecycle is fully automated from the moment code is committed.
[ Code Commit ] ──> [ Build .NET 8 ] ──> [ Run Tests ] ──> [ Build Docker Image ] ──> [ Push to Docker Hub ] ──> [ Watchtower Deploy ]

1. Build: The pipeline compiles the .NET 8 source code using the official SDK container.

2. Test: Automated test suites (unit and integration) are executed. If any test fails, the pipeline halts immediately.

3. Package: A production-ready Docker image is built using a multi-stage Dockerfile to minimize image size.

4. Publish: The resulting image is tagged (e.g., eventsphere:latest and eventsphere:<commit-sha>) and pushed to Docker Hub.

5. Continuous Deployment: The production server, running Containrrr Watchtower, detects the new image on Docker Hub and updates the running container.


### 5. Branching Strategy
We utilize a streamlined feature-branching workflow to guarantee that the main branch remains stable at all times.

* feature/* Branches: All development work, bug fixes, and chores must occur on dedicated feature branches isolated from production.

* main Branch: Represents production-ready code. Direct commits to main are strictly prohibited.

* Merges: Code can only be merged into main via an approved Pull Request (PR) after passing local reviews and basic automated status checks.

### 6. Configuration & Secrets
To adhere to cloud-native security standards, zero secrets, connection strings, or API keys are stored in the source code.

* Mechanism: .NET 8 naturally reads configuration from environment variables. Environment variables inject configuration data into the container at runtime.

* Production Secret Management: Production secrets are securely maintained on the host server (e.g., via a protected .env file or secure environment block managed within the Docker Compose file).

* Local Development: Developers use the .NET user-secrets tool or local environment variables for isolated testing.


### 7. Deployment Process
The production deployment flow requires no manual server logins during a standard release:

1. A developer opens a Pull Request from feature/* to main.

2. Upon approval and successful merge, the CI/CD automation runner initiates.

3. The runner builds the .NET application, validates tests, and pushes the new image to Docker Hub.

4. On the production host, Watchtower polls Docker Hub at scheduled intervals.

5. Watchtower detects the updated image, gracefully shuts down the old EventSphere container, and boots the new container using the exact same environment configurations.

### 8. Rollback Procedures
If a newly deployed version introduces critical bugs or regressions, the system must be reverted to the last known stable state.

Because Watchtower automatically pulls the latest tag, a rollback is executed by manually pulling and retagging the previous stable image version from Docker Hub, or by reverting the offending commit on GitHub to re-trigger the pipeline. This ensures that the application layer can be safely restored to operational status within minutes.

### 9. Monitoring & Alerts
Post-deployment health is verified through continuous operational visibility:

* Container Health Checks: Built-in Docker health checks verify that the .NET 8 Web API is responding with HTTP 200 OK on its health endpoints.

* Application Logs: Structured logs are written to standard output (stdout) within the container and collected by the host system for analysis.

* Runtime Verification: Following a release, dashboards or logs must be reviewed to ensure error rates have not spiked.

### 10. Roles & Responsibilities
* Developers: Responsible for writing clean code, authoring automated tests, validating features locally, and opening PRs.

* Maintainer / DevOps: Responsible for maintaining the CI/CD pipeline configuration, managing hosting infrastructure, securing secrets, and monitoring Watchtower health.

* The Team (Unified): Collectively responsible for verifying the production system's functionality immediately following a new release.

### 11. Runbooks (Step-by-Step Procedures)
**Runbook A: Deploying to Production**
Follow these steps to ship new code to production.

1. Approve and Merge: Complete the peer review on your Pull Request. Merge the approved feature branch into main.

2. Monitor Pipeline: Open your CI/CD dashboard (e.g., GitHub Actions) and verify that the Build, Test, and Push jobs finish with a green/success status.

3. Wait for Watchtower: Allow Watchtower up to 5 minutes to poll Docker Hub, or manually force an immediate update on the server by running:

docker run --rm -v /var/run/docker.sock:/var/run/docker.sock containrrr/watchtower --run-once eventsphere-container

4.Smoke Testing: Navigate to the live EventSphere production URL. Verify that:

5.The landing page loads instantly.

6.Users can log in.

7.A test event booking can be fetched.


**Runbook B: Emergency Rollback**
Execute these steps immediately if production breaks following a deployment.

1. Identify Stable Tag: Log into Docker Hub and locate the tag of the previous successful build (e.g., eventsphere:sha-a1b2c3d).

2. Access Production Host: SSH into the live EventSphere production server.

3. Pull and Force Previous Image: Pull the specific, known-good image version down to the host:

Bash
   docker pull your-dockerhub-username/eventsphere:sha-a1b2c3d

   4.Update Running Container: Update your local deployment file (e.g., docker-compose.yml) to point explicitly to eventsphere:sha-a1b2c3d instead of latest, then recreate the container:

Bash
   docker compose up -d --force-recreate

5. Verify Fix: Access the production application and ensure the system is functional.

6. Post-Mortem: Open an issue in the repository to document the bug, and revert the broken commit in the main branch to keep git history aligned.


