# Program 2 – Multi-Stage Dockerfile (Express App)

Develop a multi-stage Dockerfile for container orchestration.

## Project Structure

```
Program-2/
├── Dockerfile
├── package.json
├── package-lock.json   (created by npm install)
└── src/
    └── index.js
```

## Step 1: Create a project folder

```bash
mkdir Program-2
cd Program-2
mkdir src
```

## Step 2: Create src/index.js

```bash
nano src/index.js
```

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
  res.send('Hello from multi-stage Docker!');
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

Save the file and exit nano: press **Ctrl+O**, then **Enter**, then **Ctrl+X**.

## Step 3: Create package.json

```bash
nano package.json
```

```json
{
  "name": "program-2",
  "version": "1.0.0",
  "description": "A Node.js app with multi-stage Dockerfile",
  "main": "dist/index.js",
  "scripts": {
    "start": "node dist/index.js",
    "build": "mkdir -p dist && cp -r src/* dist/"
  },
  "license": "MIT",
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

## Step 4: Install Node modules

```bash
npm install
```

This creates `package-lock.json` and `node_modules`.

## Step 5: Create the Dockerfile

```bash
nano Dockerfile
```

```dockerfile
# Stage 1: Build Stage
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Production Stage
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/package.json ./
COPY --from=builder /app/package-lock.json ./
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

## Step 6: Build the image

```bash
sudo docker build -t program-2 .
```

Check that the image was created:

```bash
sudo docker images
```

## Step 7: Run the container

```bash
sudo docker run -d -p 3000:3000 --name pg2-container program-2
```

Check that the container is running:

```bash
sudo docker ps
```

## Step 8: Check the output

Open this in a web browser:

```
http://localhost:3000
```

Expected output:

```
Hello from multi-stage Docker!
```