# Program 7 – Deploy a Web App to Kubernetes using Minikube

## Step 1: Start Minikube

```bash
minikube start
minikube status
```

All should show `Running` / `Configured`.

> If it fails, run:
> ```bash
> minikube delete
> minikube start --driver=docker
> ```

## Step 2: Create a project folder

```bash
mkdir pgm7
cd pgm7
```

## Step 3: Create nginx-deployment.yaml

```bash
nano nginx-deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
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
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

## Step 4: Apply the deployment

```bash
kubectl apply -f nginx-deployment.yaml
```

## Step 5: Verify

```bash
kubectl get deployments
kubectl get pods
```

Two `nginx-deployment-...` pods with status `Running`.

## Step 6: Expose the deployment

```bash
kubectl expose deployment nginx-deployment --type=NodePort --port=80
```

## Step 7: Check the service

```bash
kubectl get services
```

## Step 8: Open in the browser

```bash
minikube service nginx-deployment
```

## Output

Opens `http://192.168.x.x:3xxxx` → **Welcome to nginx!**