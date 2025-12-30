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

## 1️⃣ Create a Linux Server (EC2 / VM)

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

## 2️⃣ Connect to the Server

```bash
ssh ubuntu@SERVER_IP
```

## 3️⃣ Install Docker on the Server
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

## 5️⃣ Create a Dockerfile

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
