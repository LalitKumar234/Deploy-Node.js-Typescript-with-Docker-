# 🚀 Deploy a Node.js App to EC2 / VM using Docker (Beginner Friendly)

This repository contains a **complete beginner-friendly guide** to deploy a **Node.js application** to a cloud server (AWS EC2 / any Linux VM) using **Docker**, **Nginx**, **HTTPS**, and **CI/CD with GitHub Actions**.

You do **NOT** need DevOps experience to follow this guide.

---

## 📌 What You Will Learn

By following this guide, you will:

- ✅ Deploy a Node.js app on a Linux server
- ✅ Run the app using Docker
- ✅ Use Nginx as a reverse proxy
- ✅ Secure your app with HTTPS (SSL)
- ✅ Set up CI/CD for automatic deployment
- ✅ Avoid common beginner mistakes (502 errors, SSH issues)

---

## 🧠 Prerequisites

You need only the basics:

- Node.js app (Express / Fastify / etc.)
- Git & GitHub account
- A Linux server (AWS EC2 / ExCloud / DigitalOcean)
- Basic terminal usage
- (Optional) A domain name

---

## 🏗️ Architecture Overview

```
Internet
↓
Nginx (HTTP → HTTPS)
↓
Node.js App (Docker, Port 3000)
```

## CI/CD Flow:
```
Local Machine → GitHub → GitHub Actions → Server
```

---

## Step 1: Create a Linux Server (EC2 / VM)

Create a VM with:
- OS: Ubuntu 22.04 or 24.04
- Open ports:
  - `22` (SSH)
  - `80` (HTTP)
  - `443` (HTTPS)

Note down:
- Public IP
- SSH username (`ubuntu`)

---

## Step 2: Connect to the Server

```bash
ssh ubuntu@SERVER_IP
```

## Step 3: Install Docker on the Server
```
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-plugin
sudo usermod -aG docker ubuntu
newgrp docker
```

#### Verify installation:
```
docker --version
docker compose version
```

## Step 4: Create a Dockerfile

Create a file named Dockerfile:
```
FROM node:20-alpine
WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY . .

EXPOSE 3000
CMD ["node", "index.js"]
```

## Step 5: Create Docker Compose File

Create docker-compose.yml:
```
services:
  app:
    build: .
    container_name: node_app
    ports:
      - "3000:3000"
    env_file:
      - .env
```

Start the app:
```
docker compose up -d --build
```

Test:
```
http://SERVER_IP:3000/health
```

## Step 6: Push Code to GitHub

Ensure your repo includes:
```
Dockerfile
docker-compose.yml
package.json
src/
```

## Step 7: Clone Repo on Server
```
git clone git@github.com:yourname/yourrepo.git
cd yourrepo
docker compose up -d --build
```

## Step 8: Add Nginx (Reverse Proxy)

Create Nginx config:
```
nginx:
  image: nginx:alpine
  ports:
    - "80:80"
  volumes:
    - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
  depends_on:
    - app
```

Restart:
```
docker compose up -d
```

## Step 9: Enable HTTPS (SSL)
```
mkdir -p certbot/www certbot/conf
```

Run Certbot:
```
docker compose run --rm certbot certonly \
  --webroot \
  --webroot-path=/var/www/certbot \
  -d yourdomain.com
```

## Step 10: Setup CI/CD (Auto Deployment)
```
ssh-keygen -t ed25519 -f github-actions-vm
```

Add Public Key to Server
```
cat github-actions-vm.pub
nano ~/.ssh/authorized_keys
```

## Step 11: Add GitHub Secrets

Go to:
GitHub → Repo → Settings → Secrets → Actions

| Name         | Value                    |
| -------------| -------------------------|
| VM_HOST      | Server IP                |
| VM_USER      | ubuntu                   |
| VM_APP_DIR   | /home/ubuntu/yourrepo    |
| VM_SSH_KEY   | PRIVATE SSH KEY          |

## Step 12: GitHub Actions Workflow

Create .github/workflows/deploy.yml:

```
name: Deploy Node App

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.VM_HOST }}
          username: ${{ secrets.VM_USER }}
          key: |
            ${{ secrets.VM_SSH_KEY }}
          script: |
            cd ${{ secrets.VM_APP_DIR }}
            git pull
            docker compose up -d --build
```

🎉 Deploy Your App

Now simply run:
```
git push
```
Your app will deploy automatically 🎯

🚨 Common Beginner Errors

❌ 502 Bad Gateway
	•	App not running
	•	Port mismatch
	•	Missing .env

❌ SSH Permission Denied
	•	Public key not added
	•	Wrong SSH user

⸻

🛡️ Best Practices
	•	❌ Never commit .env
	•	✅ Always use Docker
	•	✅ Use /health endpoint
	•	✅ Deploy via CI/CD
	•	✅ Restart via Docker only

⸻

✅ Final Result

You now have:
	•	🔒 HTTPS-secured app
	•	🐳 Dockerized Node.js
	•	🚀 Automated CI/CD
	•	☁️ Cloud-hosted deployment

⸻

🌟 Contributing

This guide is open source.
Feel free to improve, extend, or share it with others.

Happy Deploying 🚀
