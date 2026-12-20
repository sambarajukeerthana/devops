# Program 9 – Organize Pods using Labels and Namespaces

Minikube must be running (`minikube start`).

## Step 1: Create a project folder

```bash
mkdir pgm9
cd pgm9
```

## Step 2: Create namespaces.yaml

```bash
nano namespaces.yaml
```

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: v1
kind: Namespace
metadata:
  name: prod
```

## Step 3: Create pods.yaml

```bash
nano pods.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: front-dev
  namespace: dev
  labels:
    app: frontend
    env: dev
spec:
  containers:
    - name: frontend
      image: nginx
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: back-dev
  namespace: dev
  labels:
    app: backend
    env: dev
spec:
  containers:
    - name: backend
      image: nginx
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: front-prod
  namespace: prod
  labels:
    app: frontend
    env: prod
spec:
  containers:
    - name: frontend
      image: nginx
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: back-prod
  namespace: prod
  labels:
    app: backend
    env: prod
spec:
  containers:
    - name: backend
      image: nginx
      ports:
        - containerPort: 80
```

## Step 4: Apply both files

Namespaces first, then pods:

```bash
kubectl apply -f namespaces.yaml
kubectl apply -f pods.yaml
```

## Step 5: Verify pods by namespace

```bash
kubectl get pods -n dev
kubectl get pods -n prod
```

## Step 6: Filter pods by label

```bash
kubectl get pods -n dev -l app=frontend
kubectl get pods -n prod -l app=backend
```

## Output

```
kubectl get pods -n dev    →  front-dev, back-dev
kubectl get pods -n prod   →  front-prod, back-prod

kubectl get pods -n dev -l app=frontend   →  front-dev
kubectl get pods -n prod -l app=backend   →  back-prod
```