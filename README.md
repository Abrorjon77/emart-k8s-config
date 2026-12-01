# emart-k8s-config

This repo describes what runs in the emart EKS cluster. Argo CD watches the `main` branch and applies any change it sees. To change what runs in the cluster, commit and push here.

It is one of three repos:

| Repo | What it holds | How it reaches the cluster |
|---|---|---|
| `microservise emartapp` | Source code for `client`, `javaapi` and `nodeapi`, plus their GitHub Actions workflows | CI builds the images and writes the new tags into this repo |
| **`emart-k8s-config`** (this repo) | Helm chart for the app and the Argo CD Applications | Argo CD pulls it from GitHub |
| `emart-eks-terraform` | VPC, EKS, ALB controller, ExternalDNS, External Secrets, Route 53, ACM and Secrets Manager | You run `terraform apply` by hand |

## How a deploy works

1. A push to `main` in the app repo starts the workflow for the service that changed.
2. The workflow builds the image and pushes `abroor/emart-<service>:<commit sha>` (and `:latest`) to Docker Hub.
3. The workflow commits the new tag into `helm/emart/values.yaml` in this repo, with a message like `ci: update javaapi image to <sha>`.
4. Argo CD sees the commit, renders `helm/emart` and updates the Deployment in the `emart` namespace.

To roll back, revert the tag commit. Argo CD then deploys the previous image.

Argo CD syncs with `prune` and `selfHeal`, so Git always wins:
- Changes made with `kubectl` are undone.
- Resources removed from Git are deleted from the cluster.

## Layout

```
argocd/
  application.yaml            Argo CD app "emart-app": deploys helm/emart into namespace emart
  monitoring/                 One Argo CD app per file, all in namespace monitoring
    kube-prometheus-stack.yaml  Prometheus, Grafana, Alertmanager, SLO rules and dashboard
    loki.yaml                   Log storage
    alloy.yaml                  Collects pod logs and sends them to Loki
    blackbox-exporter.yaml      Checks https://registan.xyz every 30s
helm/emart/                   Helm chart for the application
  values.yaml                 Image tags, replicas, ports, ingress, MySQL settings
  templates/                  client, javaapi, nodeapi, mongodb, mysql, nginx, ingress
```

The top-level `client/`, `javaapi/`, `nodeapi/`, `mongodb/`, `mysql/`, `nginx/` folders and `namespace.yaml` are the old plain manifests from before the Helm chart. Argo CD does not read them, so editing them has no effect.

## The application (`helm/emart`)

| Component | Image | Port | Notes |
|---|---|---|---|
| client | `abroor/emart-client` | 4200 | Angular front end, served at `/` |
| javaapi | `abroor/emart-javaapi` | 9000 | Service `webapi`, served at `/webapi` |
| nodeapi | `abroor/emart-nodeapi` | 5000 | Service `api`, served at `/api` |
| mysql | `mysql:8.0.33` | 3306 | Database `books`, 5Gi `gp2` EBS volume |
| mongodb | `mongo:4` | 27017 | Database `epoc` |
| nginx | `nginx` | 80 | Disabled; replaced by the ALB Ingress |

Traffic flow: the ALB Ingress (AWS Load Balancer Controller, `target-type: ip`) routes these paths straight to the pods:
- `/webapi` → javaapi
- `/api` → nodeapi
- `/` → client

It serves `registan.xyz` and `www.registan.xyz` and redirects HTTP to HTTPS:
- ExternalDNS creates the Route 53 records.
- The controller finds the ACM certificate by hostname.

The ALB is shared with Grafana through `alb.ingress.kubernetes.io/group.name: emart`.

The MySQL password is not stored in Git. An `ExternalSecret` copies `emart/mysql` from AWS Secrets Manager into the `mysql-secret` Kubernetes Secret. External Secrets Operator reads Secrets Manager with its own IAM role (IRSA), which is set up in `emart-eks-terraform`.

## Monitoring (`argocd/monitoring`)

All monitoring runs inside the cluster, in the `monitoring` namespace. Each component is a public Helm chart pinned to a version.

- **Metrics:** Prometheus scrapes node-exporter, kubelet/cAdvisor, kube-state-metrics and the blackbox exporter over pod and node IPs inside the VPC. It keeps 2 days of data.
- **Logs:** Alloy reads every pod's logs through the Kubernetes API and pushes them to Loki. Loki runs as a single pod on a 5Gi `gp2` volume and keeps 3 days.
- **Dashboards:** Grafana is served at https://grafana.registan.xyz. It uses Prometheus and Loki as data sources and includes an `emart / SLO` dashboard. The admin login comes from `emart/grafana` in Secrets Manager.
- **Uptime and SLO:** the blackbox exporter opens https://registan.xyz every 30s. The SLO is 99.5% over 1 day.
- **Alerts:** these rules fire on the SLO:
  - `SiteDown`
  - `SiteProbeMissing`
  - `SLOErrorBudgetFastBurn`
  - `SLOBreached`

  Alertmanager sends `warning` and `critical` alerts to Slack. The webhook comes from `emart/alertmanager` in Secrets Manager.

The app services do not expose their own `/metrics` yet. Prometheus only sees their CPU, memory, restarts and whether the site responds.

## First-time setup on a new cluster

Prerequisites:
- `emart-eks-terraform` has been applied. This includes `bootstrap/` for DNS, the certificate and the secrets.
- Argo CD is installed in the `argocd` namespace.

Then register the apps once:

```sh
kubectl apply -f argocd/application.yaml
kubectl apply -f argocd/monitoring/
```

After that, everything is driven by Git. A new file in `argocd/monitoring/` also needs one `kubectl apply`, because Argo CD Applications themselves are not managed by another Application.

## Common changes

| To do this | Edit |
|---|---|
| Deploy a specific image tag by hand | `helm/emart/values.yaml` → `<service>.image.tag` |
| Scale a service | `helm/emart/values.yaml` → `<service>.replicas` |
| Change domains or ALB settings | `helm/emart/values.yaml` → `ingress` |
| Change monitoring, alerts or the SLO | `argocd/monitoring/kube-prometheus-stack.yaml` |

Check a change to the chart before pushing:

```sh
helm template emart helm/emart -n emart | less
```

To tear down, delete the Applications. Their finalizer also deletes the pods, the ALB and the volumes.

```sh
kubectl delete -f argocd/monitoring/
kubectl delete -f argocd/application.yaml
```
