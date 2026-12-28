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

## Run the application with Docker

Build the image from the project root:

```bash
docker build -t wisecow:local .
```

Run it:

```bash
docker run --rm -p 4499:4499 wisecow:local
```

In another terminal, send a request:

```bash
curl http://localhost:4499
```

## Deploy to Kubernetes

The Kubernetes manifests are in the `k8s/` directory.

Apply the Deployment and Service:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Check the Deployment and pod:

```bash
kubectl get deployment wisecow
kubectl get pods -l app=wisecow
kubectl get service wisecow
```

The application listens on port `4499`.

## HTTPS testing

The Ingress configuration uses the hostname `wisecow.local` and the Kubernetes TLS Secret `wisecow-tls`.

For local testing, the certificate is self-signed. It is not a publicly trusted certificate, so a browser or `curl` may show a certificate warning.

Create the TLS Secret locally using your own certificate and key:

```bash
kubectl create secret tls wisecow-tls \
  --cert=tls.crt \
  --key=tls.key
```

Do not commit `tls.crt` or `tls.key` to this repository.

For a local test, map the hostname to localhost in `/etc/hosts`:

```text
127.0.0.1 wisecow.local
```

Forward the Ingress controller's HTTPS port:

```bash
kubectl port-forward -n ingress-nginx \
  service/ingress-nginx-controller 8443:443
```

Then test from another terminal:

```bash
curl -k https://wisecow.local:8443
```

The `-k` option is used only because the local certificate is self-signed.

## GitHub Actions setup

The workflow is stored at:

```text
.github/workflows/docker-build.yml
```

Add these repository secrets in **Settings → Secrets and variables → Actions**:

| Secret | Purpose |
| --- | --- |
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token with permission to push images |

The workflow is configured to run on pushes to `main`.

The deployment job uses a self-hosted runner because the Kind cluster is running locally in WSL. The runner needs access to the same Kubernetes context used to manage the cluster.

Keep the runner restricted to trusted workflows. Do not run pull-request workflows from untrusted contributors on this machine.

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
