# Deployment Pipeline

This repository ships with a GitHub Actions workflow that builds a Docker image and deploys the service to the Kubernetes cluster defined in `~/echoframe.yaml`.

## Workflow Overview

- File: `.github/workflows/deploy.yaml`
- Triggers: every push to `main`, or manually via **Run workflow**
- Steps:
  1. Build and push an image to Docker Hub using `Dockerfile`
  2. Apply the Kubernetes manifests in `deployments/k8s`
  3. Forward the `postgres` service, run the Go migrator (`go run ./migrator`), then apply the service and deployment
  4. Update the running `Deployment` with the freshly built image tag

## Required GitHub Secrets

Create these repository-level secrets before running the workflow:

| Secret name | Description |
|-------------|-------------|
| `DOCKERHUB_USERNAME` | Docker Hub account name that owns the target repository |
| `DOCKERHUB_ACCESS_TOKEN` | Personal access token (or password) with permission to push images |
| `KUBECONFIG_BASE64` | Base64-encoded contents of `~/echoframe.yaml` |

Generate `KUBECONFIG_BASE64` on macOS:

```bash
cat ~/echoframe.yaml | base64 | tr -d '\n'
```

Paste the resulting value into the secret.

## Kubernetes Manifests

Manifests live under `deployments/k8s/`:

- `configmap.yaml` – exposes the application configuration as `config.yaml`
- `postgres.yaml` – spins up a one-replica PostgreSQL instance with default credentials
- `service.yaml` – publishes the gRPC port inside the cluster
- `deployment.yaml` – deploys the service and mounts the config file

The default database settings in `configmap.yaml` point to `postgres.default.svc.cluster.local`. Adjust the values to match your environment, or replace the ConfigMap with Secrets if you need to hide credentials.

## Docker Image

The image is tagged as both `docker.io/<DOCKERHUB_USERNAME>/dobrika-user-service:<commit-sha>` and `docker.io/<DOCKERHUB_USERNAME>/dobrika-user-service:latest`. The deployment (in the `default` namespace) is updated to use the commit-sha tag to avoid stale pulls.

## Manual Deployment

To run the workflow manually:

1. Navigate to **Actions → Build and Deploy**
2. Click **Run workflow**
3. Select the desired branch (default is `main`)

The job will build the image, apply manifests, and roll the deployment.

