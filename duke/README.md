# Duke
## Stack
- Kubernetes (Colima)
- Terraform
- Helm
- ArgoCD
- Kustomize
- Ingress NGINX

## Quick Start
```bash
# Start cluster
colima start --kubernetes --cpu 4 --memory 8
# Deploy infrastructure
terraform init
terraform apply
# Get ArgoCD password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
# Deploy apps
kubectl apply -k apps/nginx-demo
```

## Structure

```
duke/
├── main.tf                    # Terraform config
├── helm/                      # Helm charts (ingress-nginx, argocd)
└── apps/                      # App manifests (Kustomize)
    └── nginx-demo/
```

## Usage

```bash
# Check status
kubectl get pods -A
# Access ArgoCD
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Apply Kustomize
kubectl apply -k apps/nginx-demo
```