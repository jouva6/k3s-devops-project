# Kubernetes (k3s) DevOps Project

Projet portfolio Junior DevOps / Cloud.

Déploiement d'une application sur un cluster **Kubernetes léger (k3s)** avec :
- Deployment
- Service
- Ingress (Traefik)
- Scaling des pods

## Architecture

| Composant | Rôle |
|-----------|------|
| k3s | Cluster Kubernetes léger |
| Deployment `node-app` | Lance et maintient les pods de l'application |
| Service `node-app-service` | Load balancing interne vers les pods |
| Ingress | Exposition HTTP via Traefik |

## Fonctionnalités

- Cluster Kubernetes single-node avec k3s
- Application déployée en plusieurs replicas
- Accès web via Ingress
- Scaling horizontal des pods
- Infrastructure reproductible avec Vagrant

## Prérequis

- Vagrant
- VirtualBox

## Lancement

```bash
# Démarrer la VM
vagrant up
vagrant ssh

# Vérifier le cluster
kubectl get nodes
kubectl get pods -A

cd ~/k3s-app
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

kubectl apply -f ingress.yaml
