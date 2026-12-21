# Program - 8
## Create Kubernetes Pods using YAML Descriptors (Python / Flask)

### Course
DevOps Automation (MCA2621A)

### Description
This program demonstrates how to create and manage a Kubernetes Pod using declarative YAML descriptors. A `ConfigMap` stores the Python Flask application (`app.py`), which is mounted into a `python:3.11-slim` Pod and accessed via `kubectl port-forward`.

### Prerequisites
- **Minikube** running (`minikube start --driver=docker`)
- **kubectl** installed and configured

### Project Structure
```text
Program-8/
├── app.py
├── python-configmap.yaml
├── python-pod.yaml
└── README.md

1. Navigate to Program-8
Bash

cd ~/Documents/3rd\ sem/Devops/devops_lab_programs/Program-8
ls -la

2. Create app.py (Reference Copy)
Bash

cat << 'EOF' > app.py
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Python Flask Pod in Kubernetes (Program 8)!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
EOF

3. Create python-configmap.yaml (Mounts app.py into the Pod)
Bash

cat << 'EOF' > python-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  # ConfigMap storing the Python Flask application code
  name: python-app-config
data:
  app.py: |
    from flask import Flask

    app = Flask(__name__)

    @app.route("/")
    def home():
        return "Hello from Python Flask Pod in Kubernetes (Program 8)!"

    if __name__ == "__main__":
        app.run(host="0.0.0.0", port=5000)
EOF

4. Create python-pod.yaml (Commented Pod Descriptor)
Bash

cat << 'EOF' > python-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  # Name and labels for the Python Pod
  name: python-flask-pod
  labels:
    app: python-flask
spec:
  containers:
    - name: flask-container
      # Official lightweight Python image from Docker Hub
      image: python:3.11-slim
      # Install Flask and start the mounted Python app
      command: ["/bin/sh", "-c"]
      args: ["pip install --no-cache-dir flask && python /app/app.py"]
      # Port Flask listens on inside the container
      ports:
        - containerPort: 5000
      # Mount the ConfigMap as /app/app.py
      volumeMounts:
        - name: app-code
          mountPath: /app
  volumes:
    - name: app-code
      configMap:
        name: python-app-config
EOF

5. Apply & Verify on Minikube

Make sure Minikube is running (minikube status), then apply both manifests:
Bash

# Apply ConfigMap first, then the Pod
kubectl apply -f python-configmap.yaml
kubectl apply -f python-pod.yaml

# Watch the Pod until STATUS is Running (takes ~15-30s for pip install)
kubectl get pods -w

(Press Ctrl+C once it shows Running.)

Check logs and test the response using port-forwarding:
Bash

# View Flask startup logs
kubectl logs python-flask-pod

# Forward local port 5000 to the Pod's port 5000 (in a second terminal, or with &)
kubectl port-forward pod/python-flask-pod 5000:5000

Open http://localhost:5000 or run in another terminal:
Bash

curl http://localhost:5000

Expected Output:
Plaintext

Hello from Python Flask Pod in Kubernetes (Program 8)!

6. Clean-Up (After Verifying)
Bash

kubectl delete -f python-pod.yaml
kubectl delete -f python-configmap.yaml
