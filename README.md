# Kubernetes Flask App with kind, Helm and GitHub Actions

![CI](https://github.com/Bobo-ops01/Kubernetes-Flask-App-with-kind-Helm-and-GitHub-Actions/actions/workflows/ci.yaml/badge.svg)

A small Flask API packaged as a Docker image, deployed to a local two-node Kubernetes cluster created with kind, and managed with Helm. GitHub Actions lints the chart, builds the image, deploys it to a fresh kind cluster, and smoke-tests the endpoints.

## Architecture

```text
Flask app -> Docker image -> kind (control-plane + worker) -> Helm (Deployment + NodePort Service)
                                                               ^
GitHub Actions: lint -> build -> create kind -> deploy -> smoke test
```

## What this project demonstrates

- Building a small Flask API image with Gunicorn and a non-root container user.
- Running a local, multi-node Kubernetes cluster with kind.
- Using Helm values and templates for a Deployment and NodePort Service.
- Configuring HTTP readiness and liveness probes, plus CPU and memory requests/limits.
- Running an end-to-end Kubernetes smoke test in GitHub Actions.
- Using Helm revisions to practice upgrades and rollbacks.

## Prerequisites

Docker, kind, kubectl, and Helm installed locally.

## Run locally

Run these commands from the repository root:

```bash
kind create cluster --name flask-demo --config kind-config.yaml
kubectl wait --for=condition=Ready nodes --all --timeout=180s

docker build -t flask-app:0.1.0 ./app
kind load docker-image flask-app:0.1.0 --name flask-demo

helm upgrade --install flask-app charts/flask-app --wait --timeout 120s
kubectl get nodes
kubectl get pods -o wide
curl -sS localhost:8080
curl -sS localhost:8080/health
```

Expected health response:

```json
{"status":"ok"}
```

The kind configuration maps host port `8080` to NodePort `30080`. The chart uses `imagePullPolicy: IfNotPresent`; the locally built image must be loaded into kind with `kind load docker-image`.

## Practice Helm upgrade and rollback

The chart defaults to two replicas. Scale it to three and wait for the deployment to finish:

```bash
helm upgrade flask-app charts/flask-app --set replicaCount=3 --wait
helm history flask-app
kubectl get deployments,pods
```

Roll back to the revision that was active before the upgrade (commonly revision 1 for a fresh install):

```bash
helm rollback flask-app 1 --wait
helm history flask-app
kubectl get deployments,pods
curl -sS localhost:8080/health
```

Check `helm history flask-app` and select the intended revision if your release has a different history. A rollback creates a new Helm revision; it does not erase the previous history.

## GitHub Actions

The workflow at `.github/workflows/ci.yaml` runs on pushes to `main` and pull requests. It lints the chart, creates kind on the runner, builds and loads the image, installs the Helm release, and checks the app endpoints.

## Clean up local resources

```bash
helm uninstall flask-app
kind delete cluster --name flask-demo
```

This only removes the local Helm release and kind cluster. It does not delete the GitHub repository or its commits.

## Project structure

```text
.
├── app/                    Flask app, requirements, and Dockerfile
├── charts/flask-app/       Helm chart
├── kind-config.yaml        Two-node kind cluster and host port mapping
└── .github/workflows/      GitHub Actions CI
```
