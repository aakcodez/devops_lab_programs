# Program - 10
## Demonstrate Kubernetes Dashboard and CLI for Cluster Monitoring

### Description
This project demonstrates how to monitor and manage a Kubernetes cluster using both the Kubernetes Dashboard (Web UI) and the Kubernetes Command Line Interface (`kubectl`). The Kubernetes Dashboard offers a graphical interface to visualize cluster resources, while `kubectl` provides command-line tools to inspect, debug, and manage pods, nodes, services, and logs.

### Prerequisites
- **Minikube**
- **kubectl**
- **Docker**

### Project Structure
```text
Program-10/
├── deployment.yaml
├── service.yaml
└── README.md

Step-by-Step Execution Guide
Step 1: Initiate Minikube Allocating Specific CPUs and Memory
Bash

minikube start --cpus=2 --memory=4096

Step 2: Enable Kubernetes Dashboard
Bash

minikube dashboard

Step 3: Generate deployment.yaml via Dry-Run
Bash

kubectl create deployment nginx-deployment \
  --image=nginx:latest \
  --replicas=2 \
  --port=80 \
  --dry-run=client -o yaml > deployment.yaml

Step 4: Generate service.yaml via Dry-Run
Bash

kubectl create service nodeport nginx-service \
  --tcp=80:80 \
  --dry-run=client -o yaml | sed 's/app: nginx-service/app: nginx-deployment/g' > service.yaml

Step 5: Apply Resources
Bash

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

Step 6: Monitor Pods via CLI
Bash

kubectl get pods

Step 7: Check Nodes
Bash

kubectl get nodes

Step 8: Check Services
Bash

kubectl get svc

Step 9: Check Pod Logs
Bash

kubectl logs <pod-name>

Step 10: Describe Pods
Bash

kubectl describe pod <pod-name>

Step 11: Clean-Up Resources
Bash

kubectl delete -f service.yaml
kubectl delete -f deployment.yaml

Expected Outcomes

    Monitor and inspect cluster nodes, pods, deployments, and services using both the Kubernetes Web Dashboard and kubectl CLI.

    View real-time pod logs and detailed pod events/configurations using kubectl logs and kubectl describe.


