# Wisecow

A small containerized version of the Wisecow application, deployed to Kubernetes with an automated build and deployment workflow.

The application serves a random fortune with a cowsay-style output over HTTP.

## What this project includes

- Dockerfile to package the application and its dependencies.
- Kubernetes Deployment and Service.
- NGINX Ingress Controller for incoming traffic.
- TLS configuration for HTTPS testing.
- GitHub Actions workflow to build and publish the Docker image.
- A self-hosted GitHub Actions runner to deploy the new image to a local Kind cluster.

## Tools used

- Docker
- Kubernetes
- Kind
- NGINX Ingress Controller
- GitHub Actions
- Docker Hub
- Ubuntu on WSL

## How the workflow works

1. A change is pushed to the `main` branch.
2. GitHub Actions builds the Docker image.
3. The image is pushed to Docker Hub with a `latest` tag and a commit-based tag.
4. After the build job succeeds, the deployment job runs on the self-hosted runner.
5. The runner updates the `wisecow` Deployment in the local Kind cluster.
6. Kubernetes completes the rollout and the workflow checks its status.

The application listens on port `4499`.
Created the TLS Secret locally  certificate and key:

```bash
kubectl create secret tls wisecow-tls \
  --cert=tls.crt \
  --key=tls.key
```
curl -k https://wisecow.local:8443

Add these repository secrets in **Settings → Secrets and variables → Actions**:

## Repository layout

```text
.
├── .github/
│   └── workflows/
│       └── docker-build.yml
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── Dockerfile
├── wisecow.sh
└── README.md
```

The TLS certificate and private key are created locally and should not be stored in Git.

## Notes

- The Kubernetes setup in this project uses a local Kind cluster; it is not a public production cluster.
- The self-signed certificate is for local HTTPS testing.
- The self-hosted runner must be online for the deployment job to run.
- The image is tagged with both `latest` and the commit SHA so a deployment can use the image built for a specific commit.

## Author

Chethan
