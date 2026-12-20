# Program 5 – Run Jenkins in a Docker Container

## Step 1: Create a project folder

```bash
mkdir Program-5
cd Program-5
```

## Step 2: Create the Dockerfile

```bash
nano Dockerfile
```

```dockerfile
FROM jenkins/jenkins:latest
USER root
RUN apt-get update && apt-get install -y docker.io
USER jenkins
```

## Step 3: Create docker-compose.yml

```bash
nano docker-compose.yml
```

```yaml
services:
  jenkins:
    build: .
    image: pg5-image
    container_name: pg5-cont
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock

volumes:
  jenkins_home:
```

## Step 4: Build and run

```bash
sudo docker compose up -d
```

## Step 5: Open Jenkins

```
http://localhost:8080
```

## Step 6: Get the admin password

```bash
sudo docker logs pg5-cont
```

Copy the password shown between the `*****` lines and paste it into the **Unlock Jenkins** page.

## Step 7: Log in and complete setup

1. Click **Install suggested plugins**
2. Create an admin user → **Save and Continue** → **Save and Finish**
3. Click **Start using Jenkins**

## Output

`http://localhost:8080` shows **Getting Started → Customize Jenkins**, then the Jenkins dashboard.