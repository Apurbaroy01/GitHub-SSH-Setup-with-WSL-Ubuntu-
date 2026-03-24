# 🚀 WSL SSH + GitHub + VPS Auto Deploy (Full Setup)

Complete setup from SSH key → GitHub → VPS → Auto Deploy.

---

# 🔐 PART 1: WSL SSH SETUP

## ✅ Generate SSH Key

```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
```

Example:

```bash
ssh-keygen -t rsa -b 4096 -C "apurba@gmail.com"
```

Press Enter for all prompts.

---

## ✅ Check Key

```bash
ls ~/.ssh
```

Expected:

```
id_rsa
id_rsa.pub
```

---

## ✅ Copy Public Key

```bash
cat ~/.ssh/id_rsa.pub
```

---

## ✅ Add to GitHub

GitHub → Settings → SSH and GPG keys → New SSH Key → Paste → Save

---

## ✅ Test

```bash
ssh -T git@github.com
```

---

# 🌐 PART 2: VPS SSH SETUP

## ✅ Connect to VPS

```bash
ssh root@your_vps_ip
```

---

## ✅ Create New User (Recommended)

```bash
adduser apurba
usermod -aG sudo apurba
```

---

## ✅ Switch User

```bash
su - apurba
```

---

## ✅ Add SSH Key to VPS

On local (WSL):

```bash
cat ~/.ssh/id_rsa.pub
```

On VPS:

```bash
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste key → save

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

---

## ✅ Disable Password Login (Optional but Recommended)

```bash
sudo nano /etc/ssh/sshd_config
```

Change:

```
PasswordAuthentication no
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

---

# 📦 PART 3: CLONE PRIVATE REPO ON VPS

## ✅ Use SSH Clone

```bash
git clone git@github.com:username/repo.git
```

---

# 🐳 PART 4: DOCKER SETUP

## ✅ Install Docker

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
```

---

## ✅ Install Docker Compose

```bash
sudo apt install docker-compose -y
```

---

## ✅ Test

```bash
docker --version
docker-compose --version
```

---

# ⚙️ PART 5: PROJECT DEPLOY (Node / MERN)

## Dockerfile

```Dockerfile
FROM node:18

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm", "start"]
```

---

## docker-compose.yml

```yaml
version: "3"

services:
  app:
    build: .
    ports:
      - "5000:5000"
    restart: always
```

---

## Run Project

```bash
docker-compose up -d --build
```

---

# 🔄 PART 6: AUTO DEPLOY (GITHUB → VPS)

## ✅ Install Git

```bash
sudo apt install git -y
```

---

## ✅ Create Deploy Script

```bash
nano deploy.sh
```

Paste:

```bash
#!/bin/bash

cd /home/apurba/repo

git pull origin main

docker-compose down
docker-compose up -d --build
```

Make executable:

```bash
chmod +x deploy.sh
```

---

## ✅ Webhook Setup

GitHub → Repo → Settings → Webhooks → Add Webhook

Payload URL:

```
http://your_vps_ip:9000/deploy
```

---

## ✅ Webhook Listener (Node.js)

```js
const express = require("express");
const { exec } = require("child_process");

const app = express();

app.use(express.json());

app.post("/deploy", (req, res) => {
  exec("sh /home/apurba/deploy.sh", (err, stdout, stderr) => {
    if (err) return res.send("Error");
    res.send("Deployed");
  });
});

app.listen(9000, () => console.log("Webhook running"));
```

---

## Run Server

```bash
node server.js
```

---

# ⚠️ COMMON MISTAKES

* Using HTTPS instead of SSH
* Not adding SSH key to GitHub
* Wrong permissions on `.ssh`
* Docker not running
* Port not open

---

# 🔥 FULL FLOW

```bash
# Local (WSL)
ssh-keygen
cat ~/.ssh/id_rsa.pub

# Add key to GitHub

# VPS
ssh root@ip
adduser apurba

# Clone repo
git clone git@github.com:user/repo.git

# Run project
docker-compose up -d --build

# Push code → auto deploy
```

---

# 🎯 RESULT

* SSH secured login
* Private repo access
* Dockerized app
* Auto deployment system
