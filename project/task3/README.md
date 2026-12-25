# Task 3: GitHub Actions CI/CD Pipeline

## 1. Introduction

This task implements an automated CI/CD pipeline using GitHub Actions. The pipeline builds a Docker image of the MailHog application, pushes it to Docker Hub, and deploys the updated image to a Kubernetes cluster.

The workflow is triggered automatically whenever a new GitHub Release is published.

## 2. Technologies Used

- GitHub Actions
- GitHub Self-Hosted Runner
- Docker
- Docker Hub
- Kubernetes
- Minikube
- YAML

## 3. Project Structure

```text
project/task3/
├── README.md
└── screenshots/
```

The GitHub Actions workflow is stored separately in:

```text
.github/workflows/ci-cd.yml
```

## 4. GitHub Actions Workflow

The workflow file is named `ci-cd.yml`.

It is configured to run when a GitHub Release is published.

```yaml
on:
  release:
    types: [published]
```

The workflow uses a self-hosted runner installed on Ubuntu.

## 5. GitHub Repository Secrets

Two repository secrets were configured to authenticate with Docker Hub:

| Secret Name | Description |
|---|---|
| DOCKERHUB_USERNAME | Docker Hub username |
| DOCKERHUB_TOKEN | Docker Hub access token |

These secrets are accessed securely through GitHub Actions.

## 6. Self-Hosted Runner Configuration

A self-hosted GitHub Actions runner was installed and configured on Ubuntu.

Runner details:

- Operating System: Linux
- Architecture: x64
- Runner Name: ahmed-ubuntu
- Runner Group: Default

The runner allows GitHub Actions to access the local Minikube Kubernetes cluster.

## 7. CI/CD Pipeline Stages

### Stage 1: Checkout Repository

The workflow checks out the latest repository source code.

### Stage 2: Set Up Docker Buildx

Docker Buildx is configured to build the Docker image.

### Stage 3: Docker Hub Authentication

GitHub Actions logs into Docker Hub using repository secrets.

### Stage 4: Build and Push Docker Image

The Docker image is built using:

```text
project/task1/MailHog/Dockerfile
```

The image is pushed to Docker Hub with the release tag and the `latest` tag.

Docker Hub image:

```text
ahmed26nazir/mailhog-custom:v1.0.0
```

### Stage 5: Kubernetes Deployment

The workflow updates the MailHog deployment in the `task2` namespace using:

```bash
kubectl set image deployment/mailhog \
  mailhog=ahmed26nazir/mailhog-custom:v1.0.0 \
  -n task2
```

The deployment rollout is verified using:

```bash
kubectl rollout status deployment/mailhog -n task2
```

## 8. GitHub Release Trigger

A GitHub Release was published with the following details:

- Release Title: MailHog v1.0.0
- Tag: v1.0.0
- Target Branch: main

Publishing the release automatically triggered the GitHub Actions workflow.

## 9. Deployment Verification

The Kubernetes deployment was checked using:

```bash
kubectl get deployment mailhog -n task2
```

The pod status was checked using:

```bash
kubectl get pods -n task2
```

The deployed image was verified using:

```bash
kubectl get deployment mailhog -n task2 \
  -o=jsonpath='{.spec.template.spec.containers[0].image}'
```

Verified Docker image:

```text
ahmed26nazir/mailhog-custom:v1.0.0
```

The deployment showed 1/1 Ready, and the new MailHog pod was Running with zero restarts.

## 10. Conclusion

The GitHub Actions CI/CD pipeline was successfully implemented and tested. Publishing a new GitHub Release triggered the automated Docker build and push process, followed by deployment of the updated MailHog image to the local Kubernetes cluster.

This demonstrates automated application delivery using GitHub Actions, Docker Hub, and Kubernetes.
