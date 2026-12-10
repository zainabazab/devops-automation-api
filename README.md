
# DevOps Automation API

A Dockerized Node.js and Express backend application built as part of the Elevvo Backend Track – Module 8: DevOps Automation.

## Overview

This project demonstrates backend containerization, automated testing, and continuous integration using Docker, Docker Compose, Jest, Supertest, and GitHub Actions.

## Technologies Used

- Node.js
- Express.js
- Docker
- Docker Compose
- Jest
- Supertest
- GitHub Actions
- Git and GitHub

## Project Structure

```text
devops-automation-api/
├── .github/
│   └── workflows/
│       └── ci.yml
├── src/
│   ├── app.js
│   └── server.js
├── tests/
│   └── app.test.js
├── .dockerignore
├── .gitignore
├── Dockerfile
├── compose.yaml
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- Docker Desktop
- Git

### Run Locally

```bash
npm install
npm run dev
```

### Run Tests

```bash
npm test
```

### Build Docker Image

```bash
docker build -t devops-automation-api .
```

### Run Docker Container

```bash
docker run -d -p 3000:3000 --name devops-api-container devops-automation-api
```

### Run with Docker Compose

```bash
docker compose up -d --build
```

### Stop Docker Compose

```bash
docker compose down
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/health` | API health check |

## Automated Testing

Jest and Supertest are used to test the API endpoints.

Run:

```bash
npm test
```

## Continuous Integration

GitHub Actions automatically:

1. Checks out the repository.
2. Sets up Node.js.
3. Installs dependencies.
4. Runs automated tests.
5. Builds the Docker image.

The workflow runs on pushes and pull requests targeting the `main` branch.

## Screenshots

### Project Structure
![Project Structure](screenshots/01-project-structure.png)

### Docker Build
![Docker Build](screenshots/04-docker-build.png)

### Running Container
![Running Container](screenshots/05-container-running.png)

### Automated Tests
![Automated Tests](screenshots/07-automated-tests.png)

### GitHub Actions
![GitHub Actions](screenshots/08-github-actions.png)
## Author

Zainab Azab

GitHub: https://github.com/zainabazab
