# Program - 9
## Organize Kubernetes Pods Using Labels and Namespaces

### Description
This project demonstrates how to organize and manage Kubernetes Pods efficiently using labels and namespaces. Namespaces logically separate environments (`dev` and `prod`), while labels categorize Pods based on their role (`frontend` and `backend`).

### Prerequisites
- **Minikube**
- **kubectl**
- **Docker**

### Project Structure
```text
Program-9/
├── namespaces.yaml
├── pods.yaml
└── README.md

Step-by-Step Execution Guide
Step 1: Start Minikube
Bash

minikube start
minikube status

Step 2: Generate namespaces.yaml via Dry-Run
Bash

kubectl create namespace dev --dry-run=client -o yaml > namespaces.yaml
echo "---" >> namespaces.yaml
kubectl create namespace prod --dry-run=client -o yaml >> namespaces.yaml

Step 3: Generate pods.yaml via Dry-Run
Bash

kubectl run frontend-pod --image=nginx --port=80 -n dev --labels="app=frontend,env=dev" --restart=Never --dry-run=client -o yaml > pods.yaml
echo "---" >> pods.yaml
kubectl run backend-pod --image=nginx --port=80 -n dev --labels="app=backend,env=dev" --restart=Never --dry-run=client -o yaml >> pods.yaml
echo "---" >> pods.yaml
kubectl run frontend-pod --image=nginx --port=80 -n prod --labels="app=frontend,env=prod" --restart=Never --dry-run=client -o yaml >> pods.yaml
echo "---" >> pods.yaml
kubectl run backend-pod --image=nginx --port=80 -n prod --labels="app=backend,env=prod" --restart=Never --dry-run=client -o yaml >> pods.yaml

Step 4: Apply Namespaces & Pod YAML Files
Bash

kubectl apply -f namespaces.yaml
kubectl apply -f pods.yaml

Step 5: Verify Pods by Namespace
Bash

kubectl get pods -n dev
kubectl get pods -n prod
kubectl get pods

Step 6: Filter Pods by Label
Bash

kubectl get pods -n dev -l app=frontend
kubectl get pods -n prod -l app=backend

Step 7: Clean-Up Process
Bash

kubectl delete -f pods.yaml
kubectl delete -f namespaces.yaml

Expected Outcomes

    Use labels to logically group and filter Kubernetes pods.

    Create and manage namespaces to isolate workloads.

    Demonstrate resource organization and controlled access in the cluster.
