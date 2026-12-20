# Program 8 – Create Kubernetes Pods using YAML Descriptors

Minikube must be running (`minikube start`).

## Step 1: Create a project folder

```bash
mkdir pgm8
cd pgm8
```

## Step 2: Create the ConfigMap (holds the Node.js code)

```bash
nano node-config.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  server.js: |
    const http = require("http");
    const port = 3000;

    const server = http.createServer((req, res) => {
      res.end("Hello from Node.js running inside Kubernetes!");
    });

    server.listen(port, () => {
      console.log(`Server running at http://localhost:${port}`);
    });
```

## Step 3: Create the Pod

```bash
nano node-pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
  labels:
    app: nodejs
spec:
  containers:
    - name: nodejs
      image: node:18
      command: ["node", "/usr/src/app/server.js"]
      ports:
        - containerPort: 3000
      volumeMounts:
        - name: app-code
          mountPath: /usr/src/app
  volumes:
    - name: app-code
      configMap:
        name: app-config
```

## Step 4: Apply both files

```bash
kubectl apply -f node-config.yaml
kubectl apply -f node-pod.yaml
```

Wait until the pod shows `Running`:

```bash
kubectl get pods
```

## Step 5: Connect the port

```bash
kubectl port-forward pod/app-pod 3000:3000
```

Keep this terminal open.

## Step 6: Verify in the browser

```
http://localhost:3000
```

Output: `Hello from Node.js running inside Kubernetes!`