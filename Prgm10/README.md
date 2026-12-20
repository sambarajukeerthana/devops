# Program 10 – Kubernetes Dashboard and CLI for Cluster Monitoring

## Step 1: Start Minikube with CPUs and memory

```bash
minikube start --cpus=2 --memory=4096
```

> If Minikube was already created with other settings, run `minikube delete` first.

## Step 2: Get cluster information

```bash
kubectl get nodes
kubectl get pods
```

## Step 3: Create deployment.yaml and service.yaml

```bash
mkdir pgm10
cd pgm10
nano deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx-container
          image: nginx:latest
          ports:
            - containerPort: 80
```

```bash
nano service.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-http-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

## Step 4: Apply both files

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

## Step 5: Verify via CLI

```bash
kubectl get deployments
kubectl get pods
kubectl get svc
kubectl logs <pod-name>
```

Copy a pod name from `kubectl get pods` for the last command.

## Step 6: Open the Kubernetes Dashboard

```bash
minikube dashboard
```

Opens in the browser and shows Deployments, Pods and Replica Sets.

## Step 7: Open the service

In a new terminal:

```bash
minikube service nginx-http-service
```

## Output

```
http://<minikube-ip>:30080   →  Welcome to nginx!
http://127.0.0.1:<port>/...  →  Kubernetes Dashboard (Deployments, Pods, Replica Sets)
```