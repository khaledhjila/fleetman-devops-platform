# Fleetman — DevOps Platform on Kubernetes

A hands-on DevOps project: I deployed the Fleetman microservices demo on a Kubernetes cluster I built from scratch (1 control-plane + 2 workers) and integrated a complete CI/CD and observability toolchain.

## What I built

⚙️ Kubernetes cluster from scratch — 3 nodes (1 master, 2 workers), provisioned with kubeadm, containerd and the Flannel CNI.

🔁 CI/CD pipeline — Jenkins (see Jenkinsfile): build, test, image and deploy.

✅ Code quality — SonarQube analysis wired into the pipeline.

🐳 Containerization — Docker images for the microservices.

📊 Observability — Prometheus metrics and Grafana dashboards (see dashboard.yaml).

## Tech stack

Kubernetes · Docker · Jenkins · SonarQube · Prometheus · Grafana · Linux

## About the app

Fleetman is a well-known microservices demo application. This repository focuses on the infrastructure and DevOps engineering around it — cluster setup, CI/CD pipelines and monitoring.

## Author

Khaled Hjila — Cloud, DevOps & Infrastructure Engineering Student · linkedin.com/in/khaled-hjila
