# ArgoCD — GitOps Manifests

## Structure
argocd/
├── projects/ # AppProject: nithin-multidb-shop
└── applications/ # One Application manifest per microservice
├── nithin-multidb-ui.yaml
├── nithin-multidb-catalog.yaml
├── nithin-multidb-cart.yaml
├── nithin-multidb-orders.yaml
└── nithin-multidb-checkout.yaml

## How it works
Each Application manifest points ArgoCD to a Helm chart in this repo.
ArgoCD watches for Git changes and automatically syncs the cluster state.
Self-heal and pruning are enabled on all apps.

## Apply manually
```bash
kubectl apply -f argocd/projects/
kubectl apply -f argocd/applications/
```
Access ArgoCD UI
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Password:
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d && echo
```
