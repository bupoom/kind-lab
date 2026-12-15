# kind-lab

A hands-on place to practice Kubernetes on your own computer. It uses [kind](https://kind.sigs.k8s.io) (Kubernetes running inside Docker), so you do not need to pay for any cloud.

Made for **backend developers** (NestJS, Express, Django) who want to use Kubernetes in real work.

> The lesson notes (`guideline.md`, `explain.md`, `exercises.md`, `CURRICULUM.md`) are written in **Thai**, with key terms such as Pod, Deployment and Service kept in English. This README is in English so the repo is easy to find and understand.

## Getting started

**You need:** [Docker](https://docs.docker.com/get-docker/), [kubectl](https://kubernetes.io/docs/tasks/tools/) and [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)

```bash
git clone https://github.com/bupoom/kind-lab.git
cd kind-lab/01-basic-deployment
kind create cluster --config kind/kind-config.yaml
```

Then open `guideline.md` in that folder and follow it step by step. Each module ends with `exercises.md`: try to predict the result before you run a command, then check the answer.

## What is in each module folder

| File | Purpose |
|---|---|
| `guideline.md` | Step-by-step guide |
| `explain.md` | Explains why things work the way they do |
| `exercises.md` | Practice questions with answers |
| `*.yaml`, `Dockerfile`, `src/` | Files used in that module |
| `kind/` | Cluster settings for that module |

## Modules available now

- [x] `01-basic-deployment`: a basic Deployment and Service on kind
- [x] `01-tagging-resource`: labels and namespaces for resources
- [x] `02-networking`: Services of type ClusterIP, NodePort and LoadBalancer

## Full learning plan

15 modules in 7 phases, from the basics to a capstone 3-tier app: kubectl and YAML, config and secrets, health probes, networking, storage, debugging, scaling, security, Helm, monitoring, CI/CD, and moving to a real cluster.

See [`CURRICULUM.md`](CURRICULUM.md) for the full list and progress.

## Learn more

- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
