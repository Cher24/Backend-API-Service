# Backend API Service

A containerized RESTful backend service built with Node.js and MongoDB. Designed with production-ready practices including multi-container orchestration, environment configuration management, health monitoring, and automated CI/CD workflows.

## Tech Stack

* **Runtime:** Node.js
* **Database:** MongoDB (Mongoose)
* **Containerization:** Docker, Docker Compose
* **CI/CD:** GitHub Actions

## Key Features

* **Database Integration:** Structured data modeling and persistence with MongoDB.
* **Containerized Environment:** Isolated and reproducible development/deployment setup using Docker and Docker Compose.
* **Automated CI/CD:** Continuous integration pipeline via GitHub Actions for automated build and test verification.
* **Service Monitoring:** Dedicated health check endpoint for container orchestration and uptime verification.

## Project Structure

```text
├── .github/workflows/   # CI/CD pipeline definitions
├── src/                 # Application source code
├── .dockerignore        # Docker build exclusions
├── .env.example         # Environment variable template
├── Dockerfile           # Container image configuration
├── docker-compose.yml   # Multi-container orchestration (API + MongoDB)
└── package.json         # Dependencies and scripts
