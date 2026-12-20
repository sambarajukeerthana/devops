# Program 3 – Dockerized Flask App (Open from Another PC)

## Step 1: Create a project folder

```bash
mkdir Program-3
cd Program-3
```

## Step 2: Create app.py

```bash
nano app.py
```

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return 'Hello from Simple Flask Docker!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

## Step 3: Create the Dockerfile

```bash
nano Dockerfile
```

```dockerfile
FROM python:3-slim
WORKDIR /app
RUN pip install --no-cache-dir flask
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

## Step 4: Build the image

```bash
sudo docker build -t program-3 .
```

## Step 5: Run the container

```bash
sudo docker run -d -p 5000:5000 --name pg3-container program-3
```

## Step 6: Check the output on this PC

```
http://localhost:5000
```

Output: `Hello from Simple Flask Docker!`

## Step 7: Open it from another PC on the same network

Find this PC's IP address:

```bash
hostname -I
```

On the other PC, open (use the first IP shown):

```
http://<host-ip>:5000
```

Output: `Hello from Simple Flask Docker!`