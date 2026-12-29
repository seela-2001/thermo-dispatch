# ThermoDispatch — DevOps & Cloud Architecture

> Infrastructure, delivery, Kubernetes operations, and deployment reference.

ThermoDispatch is a heat-aware route-planning platform with a React frontend, Django REST backend, and PostgreSQL data layer. This document covers its DevOps deployment model. For application features and local development, see the [main README](README.md).

## Architecture at a glance

![ThermoDispatch AWS architecture](docs/images/thermodispatch-aws-architecture.svg)

Traffic enters through an AWS Application Load Balancer managed by the AWS Load Balancer Controller. Kubernetes Ingress defines routing configuration; the ALB is the external load-balancing resource. Inside EKS, frontend and backend run as separate Deployments behind Services. PostgreSQL runs as a StatefulSet with a dedicated Service.

> **Environment distinction:** PostgreSQL is optional for local development when database-backed models are not needed. The Kubernetes deployment described here uses a PostgreSQL StatefulSet.

## Technology overview

| Area | Technology | Responsibility |
|---|---|---|
| Containers | Docker | Package frontend and backend |
| CI | GitHub Actions | Validate, build, publish images |
| Registry | Docker Hub | Store versioned images |
| Orchestration | Kubernetes on AWS EKS | Run application workloads |
| Packaging | Helm | Configure Kubernetes resources |
| GitOps | Argo CD | Reconcile desired state from Git |
| Image automation | Argo CD Image Updater | Update Helm image parameters |
| Secrets | Sealed Secrets | Encrypt Kubernetes secret manifests |
| Scaling | HPA | Scale backend replicas by CPU |
| Network security | NetworkPolicies | Restrict pod communication |
| Infrastructure | Terraform | Provision AWS networking and EKS |
| Ingress | AWS Load Balancer Controller / ALB | External application access |

## 1. AWS and Kubernetes architecture

![ThermoDispatch AWS architecture](docs/images/thermodispatch-aws-architecture.svg)

### Request path

1. A user reaches the application through the AWS Application Load Balancer.
2. The ALB forwards traffic according to Kubernetes Ingress configuration.
3. The frontend Service routes traffic to frontend Pods.
4. Frontend-to-backend requests use the backend Service.
5. The backend connects to PostgreSQL through its Service.

EKS provides the managed Kubernetes control plane; application workloads run on configured worker nodes.

### Workloads and Services

| Workload | Kubernetes controller | Service |
|---|---|---|
| Frontend | Deployment | `thermoroute-frontend` |
| Backend | Deployment | `thermoroute-backend` |
| PostgreSQL | StatefulSet | `thermoroute-postgres` |

The application namespace is `thermoroute`.

## 2. Containerization

The frontend and backend are built and shipped separately:

| Component | Image |
|---|---|
| Backend | `sohila12/thermoroute-backend:<tag>` |
| Frontend | `sohila12/thermoroute-frontend:<tag>` |

Use traceable version tags (including Git commit SHA tags where configured) rather than relying only on `latest`. This makes deployed versions identifiable and supports controlled rollbacks.

## 3. CI/CD with GitHub Actions

![ThermoDispatch CI/CD and GitOps flow](docs/images/thermodispatch-cicd-gitops.svg)

Frontend and backend pipelines are maintained separately. The documented pipeline performs repository checkout, validation/testing, Docker image building, registry authentication, and image publishing to Docker Hub.

- Build frontend and backend independently.
- Tag images with traceable versions.
- Push images to Docker Hub.
- Store registry credentials in GitHub Actions secrets; never commit credentials.

CI publishes images; deployment is handled through GitOps.

## 4. GitOps with Argo CD

Argo CD continuously reconciles the cluster with desired state stored in Git.

| Setting | Value |
|---|---|
| Helm chart path | `helm/thermoroute` |
| Kubernetes namespace | `thermoroute` |
| Automated sync | Enabled |
| Prune | Enabled |
| Self-heal | Enabled |

Deployment configuration is maintained in Git and packaged in Helm. Argo CD watches the configured repository path and applies the desired state to EKS. Prefer Git changes over unmanaged manual edits in the cluster.

## 5. Automated image updates

![ThermoDispatch CI/CD and GitOps flow](docs/images/thermodispatch-cicd-gitops.svg)

Argo CD Image Updater monitors published images and updates the Helm parameters used by the Argo CD application:

1. GitHub Actions builds and pushes an image.
2. Image Updater detects an eligible image tag.
3. Image Updater updates the configured Helm image parameters.
4. Argo CD reconciles the updated desired state.
5. Kubernetes rolls out the updated workload.

Exact image-selection rules and parameter names are defined by the repository's Image Updater configuration.

## 6. Kubernetes resources

![ThermoDispatch Kubernetes resources](docs/images/thermodispatch-kubernetes-resources.svg)

### Deployments and Services

Frontend and backend are separate Deployments, each exposed through its own Kubernetes Service. PostgreSQL is deployed as a StatefulSet and exposed through its database Service.

### Resource requests and limits

Example values documented for application containers:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

Requests inform scheduling; limits constrain container resource consumption. Confirm final values in Helm values and rendered manifests before changing production sizing.

### Horizontal Pod Autoscaler

| Setting | Value |
|---|---:|
| Minimum replicas | 2 |
| Maximum replicas | 5 |
| Target CPU utilization | 70% |

The backend HPA adjusts replica count based on observed CPU utilization within the configured bounds.

### Health probes

- **Liveness:** detects a container that is no longer functioning; Kubernetes can restart it.
- **Readiness:** indicates whether a Pod should receive traffic. Unready Pods are removed from Service endpoints.

### NetworkPolicies

NetworkPolicies restrict pod-to-pod communication. The intended application flow is **Frontend → Backend → PostgreSQL**. This is a high-level application flow, not an exhaustive allow-list: DNS, ingress-controller, monitoring, and required egress paths must also be considered in the actual policies.

## 7. Secrets and configuration

Sensitive settings identified by the project include:

- `SECRET_KEY`
- `DB_PASSWORD`
- `POSTGRES_PASSWORD`
- `FORTYGUARD_API_KEY`
- `GEOAPIFY_API_KEY`
- `TOMTOM_API_KEY`

Sealed Secrets allow encrypted secret manifests to be stored in Git. The Sealed Secrets controller decrypts them inside the cluster into Kubernetes Secret resources.

Never commit plaintext credentials, local `.env` files, or unencrypted secret values. Keep non-sensitive configuration separate from secret material.

## 8. AWS infrastructure with Terraform

![ThermoDispatch Terraform infrastructure](docs/images/thermodispatch-terraform-infrastructure.svg)

The documented Terraform layer defines:

- AWS provider configuration
- VPC
- Public and private subnets
- NAT Gateway
- EKS cluster
- EKS node group

Typical workflow:

```bash
terraform init
terraform plan
terraform apply
```

To remove the environment:

```bash
terraform destroy
```

> Run `terraform destroy` only when the entire environment is intentionally being removed. Review the plan carefully before applying or destroying infrastructure.

## 9. End-to-end deployment lifecycle

1. A developer pushes application code.
2. GitHub Actions validates and builds the relevant image.
3. The image is pushed to Docker Hub with a traceable tag.
4. Argo CD Image Updater detects an eligible image and updates Helm parameters.
5. Argo CD reconciles the desired state.
6. Helm configuration is rendered/applied to EKS.
7. Kubernetes updates the relevant workload.
8. The AWS ALB exposes the application to end users.

Application configuration changes follow GitOps too: update Helm configuration in Git and let Argo CD synchronize it.

## 10. Useful Kubernetes commands

```bash
kubectl get all -n thermoroute
kubectl get pods -n thermoroute
kubectl get deployments,statefulsets -n thermoroute
kubectl get svc -n thermoroute
kubectl get ingress -n thermoroute
kubectl logs <pod-name> -n thermoroute
kubectl describe pod <pod-name> -n thermoroute
kubectl get hpa -n thermoroute
kubectl get networkpolicy -n thermoroute
```

## 11. Useful Helm commands

```bash
helm template thermoroute ./helm/thermoroute -n thermoroute
helm lint ./helm/thermoroute
helm upgrade --install thermoroute ./helm/thermoroute -n thermoroute --create-namespace
helm list -n thermoroute
helm history thermoroute -n thermoroute
```

When Argo CD owns the application, prefer Git changes and Argo CD reconciliation over a separate manual Helm release that could compete with GitOps.

## 12. Useful Argo CD commands

```bash
kubectl get applications -n argocd
kubectl get application thermoroute-application -n argocd
kubectl describe application thermoroute-application -n argocd
```

## 13. Troubleshooting workflow

1. **Pod status:** `kubectl get pods -n thermoroute` — look for `Pending`, `CrashLoopBackOff`, and `ImagePullBackOff`.
2. **Events and configuration:** `kubectl describe pod <pod-name> -n thermoroute` — inspect scheduling, image-pull, probe, volume, and container events.
3. **Logs:** `kubectl logs <pod-name> -n thermoroute`.
4. **Services/endpoints:** `kubectl get svc,endpoints -n thermoroute` — verify selectors and ready endpoints.
5. **Ingress/ALB:** `kubectl describe ingress -n thermoroute` — inspect events and controller logs if provisioning or target health fails.
6. **Autoscaling/policies:** `kubectl get hpa,networkpolicy -n thermoroute`.
7. **GitOps:** `kubectl describe application thermoroute-application -n argocd`.

Identify whether the issue belongs to the application, image, workload, Service, Ingress/ALB, or Argo CD reconciliation layer before changing resources.

## 14. DevOps practices represented

- Separate frontend and backend images
- Automated GitHub Actions build and publish pipelines
- Traceable image tags
- Kubernetes Deployments, Services, and PostgreSQL StatefulSet
- Helm-based configuration
- Argo CD GitOps reconciliation
- Automated image updates through Helm parameters
- AWS EKS and ALB-based ingress
- Terraform-managed AWS infrastructure
- Backend HPA and resource requests/limits
- Liveness and readiness probes
- Kubernetes NetworkPolicies
- Sealed Secrets for sensitive configuration

## Project outcome

The setup provides a repeatable path from source changes to container images and Kubernetes workloads on AWS EKS. CI builds and publishes images, Image Updater maintains configured image parameters, and Argo CD reconciles the Helm-based desired state. Terraform provides version-controlled infrastructure definitions, while Kubernetes resources support service discovery, scaling, health management, and network isolation.

---

**Related documentation:** [Application README](README.md) · [Helm chart](helm/thermoroute) · [Terraform configuration](terraform)
