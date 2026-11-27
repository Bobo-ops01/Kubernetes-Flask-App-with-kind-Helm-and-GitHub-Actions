# Kubernetes Flask App with kind, Helm and GitHub Actions

![CI](https://github.com/Bobo-ops01/Kubernetes-Flask-App-with-kind-Helm-and-GitHub-Actions/actions/workflows/ci.yaml/badge.svg)

A small Flask app packaged as a Docker image, deployed to a local two-node Kubernetes cluster (kind) with a hand-written Helm chart, and tested automatically by GitHub Actions on every push.

## Architecture

Flask app -> Docker image -> kind cluster (control-plane + worker) -> Helm chart (Deployment + NodePort Service) -> GitHub Actions CI

## What it demonstrates

- Containerizing a Flask app (non-root user, gunicorn)
- A local multi-node Kubernetes cluster with kind, with a host port mapped to a NodePort
- A Helm chart written from scratch: Deployment, Service, values, readiness and liveness probes, resource requests and limits
- CI that lints the chart, builds the image, creates a kind cluster on the runner, installs the chart with `--wait`, and smoke-tests the endpoints

## Prerequisites

Docker, kind, kubectl and Helm.

## Run it locally

```bash
docker build -t flask-app:0.1.0 ./app
kind create cluster --name flask-demo --config kind-config.yaml
kind load docker-image flask-app:0.1.0 --name flask-demo
helm install flask-app charts/flask-app --wait
curl localhost:8080
curl localhost:8080/health
```

Clean up:

```bash
helm uninstall flask-app
kind delete cluster --name flask-demo
```

## Screenshots

Cluster and pods:

![Cluster and pods](docs/images/cluster-and-pods.png)

Endpoint responses:

![curl output](docs/images/curl-output.png)

Passing CI run:

![CI run](docs/images/ci-run.png)

## Project structure

```
.
├── app/                    Flask app and Dockerfile
├── charts/flask-app/       Helm chart
├── kind-config.yaml        Two-node kind cluster with port mapping
└── .github/workflows/      CI workflow
```

## Key lessons

- kind nodes cannot pull from the local Docker daemon, so the image must be loaded with `kind load docker-image` and the chart uses `imagePullPolicy: IfNotPresent`
- `helm install --wait` and a retry loop in the smoke test avoid race conditions while pods start
