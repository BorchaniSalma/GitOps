# GitOps (early iteration)

> **This repository is no longer maintained.** It is an early iteration from October 2024. The complete, maintained project is **[GitOps-Driven-Python-Application-Deployment](https://github.com/BorchaniSalma/GitOps-Driven-Python-Application-Deployment)**. That project adds a CI pipeline, SHA-tagged images, Terraform, alerting and a DORA metrics dashboard.

A first experiment with GitOps on a local cluster. A "Hello, World" Flask app runs on **Minikube**, and **Argo CD** keeps the cluster in sync with this repository. It also tried monitoring with the **Prometheus Operator** (`ServiceMonitor` and `PrometheusRule`).

## Architecture

```mermaid
flowchart LR
    dev([Developer]) -->|docker build + push| hub[("Docker Hub<br/>salmaborchani/gitops-demo:latest")]
    dev -->|git push master| repo[("This repository<br/>manifests")]
    argo["Argo CD<br/>auto-sync, prune, self-heal"] -->|watches| repo
    argo -->|applies| k8s["Minikube<br/>Deployment + Service"]
    hub -->|image pull| k8s
```

## Contents

| File | Description |
|---|---|
| `app.py` | Flask "Hello, World" app on port 5000 |
| `Dockerfile` | Image for the app |
| `deployment.yaml`, `service.yaml` | Kubernetes Deployment (1 replica) and ClusterIP Service (port 80 → 5000) |
| `argocd-app.yaml` | Argo CD Application: syncs the repository root on `master` into the `default` namespace |
| `ServiceMonitor.yaml`, `PrometheusRule.yaml` | Prometheus Operator resources: a `/metrics` scrape and a high-CPU alert |

## How to run

**Requirements:**
- Docker
- [Minikube](https://minikube.sigs.k8s.io)
- `kubectl`

The Minikube binary is not stored in this repository, so install it from its website.

1. **Start a cluster** and install Argo CD:

   ```bash
   minikube start
   kubectl create namespace argocd
   kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   ```

2. **Build and push the image** (replace the repository with your own Docker Hub account):

   ```bash
   docker build -t salmaborchani/gitops-demo:latest .
   docker push salmaborchani/gitops-demo:latest
   ```

3. **Register the application.** Argo CD then syncs the manifests from this repository:

   ```bash
   kubectl apply -f argocd-app.yaml
   kubectl get applications -n argocd
   ```

4. **Open the app:**

   ```bash
   kubectl port-forward svc/flask-service 8080:80
   curl localhost:8080
   ```

## Known limitations

These are the reasons this iteration was replaced:

- **No CI.** The image is built and pushed by hand, and it always uses the `latest` tag. A new image therefore does not change Git, and Argo CD cannot tell that anything changed.
- **The monitoring resources do not work as written:**
  - The app has no `/metrics` endpoint.
  - The ServiceMonitor targets a port named `http`, but the Service port has no name.
  - The ServiceMonitor lives in the `monitoring` namespace with no `namespaceSelector`, while the Service is in `default`.
  - The CPU rule filters on the Docker `name` label, which Kubernetes does not set.
- **Missing CRDs.** Argo CD syncs the whole repository root. On a cluster without the Prometheus Operator CRDs, the `ServiceMonitor` and `PrometheusRule` resources fail to sync.

The follow-up project fixes all of these. It adds GitHub Actions with commit-SHA tags, scraping through pod annotations, application metrics, and a manifests-only `k8s/` folder.

## License

[MIT](LICENSE) © Salma Borchani
