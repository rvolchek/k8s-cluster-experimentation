# K8s-cluster-experimentation 
This repo bootstraps and builds a small K3s cluster running on my homelab (RTX 5070 Ti). 
It is a reference implementation of an AI infra platform: notebooks, pipelines, training and model serving.
Full design doc with animated diagrams: https://rvolchek.github.io/k8s-cluster-experimentation/architecture.html

It's a very simple GitOps setup: I can just add to apps/, push to the repo, and Argo will pull it down and install it.
bootstrap/: holds the one-time setup: the Tailscale operator, Argo itself, and one root app that points at apps/.
apps/ holds the list of apps to install, which Argo watches, and manifests/ holds configuration per-app.

## Goals
- Destroy and rebuild the cluster and its workloads from Git.
- Reach the cluster remotely from a web browser.
- Run small (distributed) training and serving workloads.

## Components

| Component | Role |
|---|---|
| Tailscale operator | Private access to the frontend |
| Argo CD | Installs everything under `apps/` |
| Headlamp | Read-only web UI for the cluster |
| NVIDIA GPU Operator | Lets pods request the GPU |
| Istio, Dex | Kubeflow routing and login |
| Kubeflow Workspaces | JupyterLab notebooks, Pytorch image |
| Kubeflow Pipelines | Workflow orchestration on a shared volume |
| Kubeflow Trainer, KubeRay | Distributed training and compute |
| Kubeflow Hub | Model registry and catalog |
| KServe and vLLM | language model serving |

Kubeflow components come from the Kubeflow Community Distribution, 26.10.0.

## Repo layout

| Path | Contents |
|---|---|
| `bootstrap/` | One-time setup: Tailscale operator, Argo CD and the root app |
| `apps/` | Argo CD Application files, one per component |
| `manifests/` | Configuration kept in this repo, used by the apps |
| `docs/` | Design doc, published with GitHub Pages |
| `kubeflow/` | Upstream Kubeflow example, for reference only |

## Architecture

### High-level design

[![High-level design: a MacBook connects to a desktop PC that runs training and serving on an RTX 5070 Ti](docs/arch-1-high-level.gif)](https://rvolchek.github.io/k8s-cluster-experimentation/architecture.html)

### K3s cluster

[![K3s cluster architecture: MacBook, Tailscale, GitOps repo, Argo CD, apps, Kubernetes API and workloads](docs/arch-2-architecture.gif)](https://rvolchek.github.io/k8s-cluster-experimentation/architecture.html)

### Cluster detail

[![Cluster detail: training and serving a small model through Kubeflow, KServe and vLLM](docs/arch-3-cluster-detail.gif)](https://rvolchek.github.io/k8s-cluster-experimentation/architecture.html)

