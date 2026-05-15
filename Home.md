## 1. Overview

This document describes the deployment process for the EventSphere platform, a web-based event booking system built with .NET 8, Docker, and CI/CD automation.

## 2. Deployment Philosophy

Deployments follow a simple and reliable approach: code is tested before release, automation is preferred, and production updates must be safe and reversible.

## 3. Environments

The system uses two main environments:

Development (dev): for testing and validation
Production (prod): live system used by end users

## 4. CI/CD Pipeline

The pipeline automates the process from code commit to deployment:

Build the application
Run tests
Create Docker image
Push image to Docker Hub
Automatically deploy via Watchtower

## 5. Branching Strategy

The project follows a simple branching model:

main → production-ready code
feature/* → development work
All changes must be merged into main before deployment.

## 6. Configuration & Secrets

Sensitive data (e.g., API keys, database credentials) are managed through environment variables and are never stored in the source code.

## 7. Deployment Process

Deployment is performed by updating the Docker image:

Code is pushed to repository
CI/CD builds and pushes image
Watchtower detects new version
Container is automatically updated

## 8. Rollback Procedures

If a deployment fails:

Revert to the previous Docker image version
Restart the container with the last stable release

## 9. Monitoring & Alerts

System health is monitored using logs and runtime checks to ensure the application is running correctly after deployment.

## 10. Roles & Responsibilities

Developers: implement features and test code
Maintainer/DevOps: manages deployments and infrastructure
Team: verifies system functionality after release
## 11. Runbooks (Step-by-Step Procedures)

*  Deploy to Production
Merge code into main
Wait for CI/CD pipeline to complete
Verify new version is deployed via Docker
Test basic functionality

*  Rollback Deployment
Identify last stable version
Pull previous Docker image
Restart container
Verify system is working correctly
