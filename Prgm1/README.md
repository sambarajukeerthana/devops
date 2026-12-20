# Program 1 – Flask App in a Docker Container

Build a Dockerfile to create and run a Flask program.

## Project Structure

```
Program-1/
├── app.py
└── Dockerfile
```

## Step 1: Create a project folder

```bash
mkdir Program-1
cd Program-1
```

## Step 2: Create app.py

```bash
nano app.py
```

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello World'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Save the file and exit nano: press **Ctrl+O**, then **Enter**, then **Ctrl+X**.

## Step 3: Create the Dockerfile

```bash
nano Dockerfile
```

```dockerfile
FROM python
WORKDIR /app
RUN pip install --no-cache-dir flask
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

## Step 4: Build the image

```bash
sudo docker build -t program-1 .
```

Check that the image was created:

```bash
sudo docker images
```

## Step 5: Run the container

```bash
sudo docker run -d -p 5000:5000 --name pg1-container program-1
```

Check that the container is running:

```bash
sudo docker ps
```

## Step 6: Check the output

Open this in a web browser:

```
http://localhost:5000
```

Expected output:

```
Hello World
```
