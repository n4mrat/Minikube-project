# Task 5 - Build a Kubernetes Cluster Locally with Minikube

## Objective
Deploy and manage apps in Kubernetes using Minikube.

## Tools Used
- Minikube
- kubectl
- Docker

## Steps Followed
1. Installed Minikube and started the cluster.
2. Created a deployment for Nginx.
3. Exposed the app using a NodePort service.
4. Verified pods and services using `kubectl get pods` and `kubectl get svc`.
5. Scaled the deployment using `kubectl scale deployment nginx-deployment --replicas=3`.
6. Used `kubectl describe` to check logs and details.

## Commands Used
```bash
minikube start
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods
kubectl get svc
kubectl scale deployment nginx-deployment --replicas=3
kubectl describe pod <pod-name>
minikube stop
```

## Outcome
Understood Kubernetes basics, deployments, and scaling using Minikube.
