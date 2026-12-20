# Program 4 – Integrate Git with Docker

## Step 1: Create a project folder

```bash
mkdir Program-4
cd Program-4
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
    return 'Hello before change'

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

## Step 4: Build the image and run the container

```bash
sudo docker build -t program-4 .
sudo docker run -d -p 5000:5000 --name pg4-container program-4
```

Check: `http://localhost:5000` → `Hello before change`

## Step 5: Create a repo on GitHub

1. Log in at https://github.com/login
2. **+** → **New repository** → Name: `Program-4` → **Create repository**
3. Create a token: **Profile → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token** (tick `repo`). Copy it.

## Step 6: Push the code to the repo

```bash
git init
git add .
git commit -m "First commit"
git branch -M main
git remote add origin https://github.com/<username>/Program-4.git
git push -u origin main
```

When asked: enter your GitHub **username**, and paste the **token** as the password.

> If `git commit` asks who you are, run these once and commit again:
> ```bash
> git config --global user.name "Your Name"
> git config --global user.email "you@example.com"
> ```

## Step 7: Change app.py

```bash
nano app.py
```

Change the return line to:

```python
    return 'Hello after committing'
```

## Step 8: Verify the change

```bash
git diff
```

## Step 9: Push the new code

```bash
git add app.py
git commit -m "Second push after change"
git push -u origin main
```

## Step 10: Verify in the repo

On GitHub, open the repo → **Commits**. Both commits are listed.

Output:

```
First commit             → return 'Hello before change'
Second push after change → return 'Hello after committing'
```