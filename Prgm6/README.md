# Program 6 – Push an Image to Docker Hub and GitHub (GHCR)

Replace `<dockerhub-user>` and `<github-user>` with your usernames.
For GHCR, the GitHub username must be in **lowercase**.

## Step 1: Create the Dockerfile and test the image

```bash
mkdir pgm6
cd pgm6
nano Dockerfile
```

```dockerfile
FROM alpine:latest
CMD ["echo", "Hello World"]
```

```bash
sudo docker build -t pgm6 .
sudo docker run -it pgm6
```

Output: `Hello World`

## Step 2: Push the image to Docker Hub

1. Log in at https://hub.docker.com → **Account settings → Personal access tokens → Generate new token**
2. Name it, set access to **Read & Write** → **Generate**. Copy the token.

```bash
sudo docker login -u <dockerhub-user>
```

Paste the Docker Hub token as the password.

```bash
sudo docker tag pgm6 <dockerhub-user>/pgm6
sudo docker push <dockerhub-user>/pgm6
```

## Step 3: Push the image to GHCR

1. GitHub → **Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**
2. Name it, tick **repo** and **write:packages** → **Generate token**. Copy the token.

```bash
sudo docker login ghcr.io -u <github-user>
```

Paste the GitHub token as the password.

```bash
sudo docker tag pgm6 ghcr.io/<github-user>/pgm6
sudo docker push ghcr.io/<github-user>/pgm6
```

## Step 4: Push the code to a new GitHub repo

Create a new repo on GitHub named `pgm6`, then:

```bash 
git init
git add .
git commit -m "pgm6 push"
git branch -M main
git remote add origin https://github.com/<github-user>/pgm6.git
git push -u origin main
```

When asked: enter your GitHub **username**, and paste the **GitHub token** as the password.

## Step 5: Verify

| Where | Link | What you see |
|---|---|---|
| Docker Hub | `hub.docker.com/repositories/<dockerhub-user>` | `<dockerhub-user>/pgm6` |
| GitHub Packages | `github.com/<github-user>?tab=packages` | 1 package: `pgm6` |
| GitHub Repo | `github.com/<github-user>/pgm6` | `Dockerfile` |