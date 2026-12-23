# Food Center Application – DevSecOps Automation

## Project Overview

This project demonstrates the implementation of a DevSecOps CI/CD pipeline for a Food Center web application using AWS, Jenkins, Docker, SonarQube, OWASP Dependency-Check, Trivy, and Kubernetes (K3s).

The objective is to automate application building, security scanning, containerization, and deployment.

## Technologies Used

| Category | Tools |
|---|---|
| Cloud | AWS EC2 |
| CI/CD | Jenkins |
| Version Control | Git, GitHub |
| Code Quality | SonarQube |
| Dependency Security | OWASP Dependency-Check |
| Containerization | Docker |
| Image Security | Trivy |
| Container Orchestration | Kubernetes (K3s) |
| Application | React.js, Node.js |

## Project Architecture

1. Developer pushes application code to GitHub.
2. Jenkins fetches the latest source code.
3. SonarQube performs code quality analysis.
4. Node.js installs application dependencies.
5. OWASP Dependency-Check scans project dependencies.
6. Docker builds the application image.
7. Trivy scans the filesystem and Docker image.
8. Docker image is pushed to Docker Hub.
9. Application is deployed using Kubernetes (K3s).

**Note:** Kubernetes deployment is currently configured separately from the Jenkins pipeline. Full automated Kubernetes deployment through Jenkins is a planned improvement.

## DevSecOps Pipeline

The Jenkins pipeline includes:

- Workspace cleanup
- GitHub source code checkout
- SonarQube analysis
- NPM dependency installation
- OWASP Dependency-Check
- Docker image building
- Trivy filesystem scanning
- Trivy Docker image scanning
- Docker Hub image publishing
- Application deployment

## Kubernetes Deployment

The application is deployed on a single-node K3s cluster.

**Kubernetes configuration files:**

```text
kubernetes/
├── namespace.yaml
├── deployment.yaml
└── service.yaml
```

### Deployment Details

- Namespace: `food-center`
- Deployment: `food-center`
- Replicas: 1
- Container Port: 3000
- Service Type: NodePort
- NodePort: 30080

### Kubernetes Commands

Check cluster nodes:

```bash
kubectl get nodes
```

Check application pods:

```bash
kubectl get pods -n food-center
```

Check services:

```bash
kubectl get svc -n food-center
```

Check deployment:

```bash
kubectl get deployments -n food-center
```

## Application Access

The application is exposed through Kubernetes NodePort.

```text
http://13.232.22.205/:30080
```

Make sure the AWS Security Group allows inbound TCP traffic on port `30080`.

## Repository Structure

```text
food-center-application/
│
├── public/
├── src/
├── kubernetes/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   └── service.yaml
│
├── Dockerfile
├── Jenkinsfile
├── package.json
├── package-lock.json
└── README.md
```

## Future Enhancements

- Integrate Kubernetes deployment into Jenkins CI/CD.
- Implement Prometheus monitoring.
- Configure Grafana dashboards.
- Add automated application health checks.
- Improve container security and resource optimization.

## Learning Outcomes

Through this project, I gained practical experience with:

- AWS cloud infrastructure.
- CI/CD pipeline automation.
- DevSecOps security integration.
- Docker containerization.
- Kubernetes application deployment.
- Linux and server administration.

---

**Project Type:** Student DevSecOps Project

**Author:** Project Developer

**GitHub Repository:** [Food Center Application](https://github.com/sandhyaj11/food-center-application)
