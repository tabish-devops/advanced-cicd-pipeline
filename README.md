# Advanced CI/CD Pipeline – CloudOps Command Center

Automated CI/CD project using Jenkins, Docker, GitHub, and Node.js.

## Technologies
- Jenkins – CI/CD Pipeline
- Docker – Containerization
- Git & GitHub – Version Control
- Node.js & Express.js – Application
- Docker Hub – Image Registry

## Pipeline Workflow
1. Checkout source code from GitHub.
2. Install dependencies using `npm ci`.
3. Run automated tests using `npm test`.
4. Build Docker image.
5. Push image to Docker Hub.
6. Deploy application using Docker.

## Project Screenshots

### Application Dashboard
![Application Dashboard](screenshots/dashboard.png)

### Jenkins Pipeline – Build #8 Success
![Jenkins Pipeline](screenshots/jenkins-pipeline.png)

## Docker Hub
[View Docker Image](https://hub.docker.com/r/mullani/devops-employee-portal)

Image tags: `8`, `latest`

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/dashboard` | Application Dashboard |
| `/health` | Health Check |
| `/api/info` | Application Information |

## Run with Docker

```bash
docker pull mullani/devops-employee-portal:latest

docker run -d --name devops-portal -p 3001:3000 mullani/devops-employee-portal:latest
```

Open: `http://localhost:3001/dashboard`

## Project Highlights
- Automated Jenkins CI/CD pipeline.
- Automated application testing.
- Docker image build and push.
- Successful Docker deployment.
- All pipeline stages completed successfully.

## Author
**Tabish Mullani**

[GitHub](https://github.com/tabish-devops) | [LinkedIn](https://www.linkedin.com/in/tabish-mullani/)