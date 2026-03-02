# gcp-vm-webserver
Deploying a web server on Google Cloud using Compute Engine

# 🚀 GCP VM Web Server Project

## 📌 Project Overview

In this project, I deployed a Linux virtual machine on Google Cloud using Compute Engine and configured it to host a simple static website using Nginx.

This project demonstrates foundational cloud engineering skills including:
- VM provisioning
- SSH access
- Linux server configuration
- Firewall rules
- Public IP configuration
- Basic networking concepts

---

## 🏗️ Architecture

User → Internet → Firewall Rule (Port 80) → Compute Engine VM → Nginx → Static HTML Page

(Insert architecture diagram image here later)

---

## 🛠️ Services Used

- Google Compute Engine
- Google Cloud VPC (default network)
- Firewall Rules
- Linux (Debian/Ubuntu)
- Nginx

---

## ⚙️ Deployment Steps

### 1️⃣ Create VM Instance
- Machine type: e2-micro
- Region: (free tier eligible region)
- OS: Ubuntu 22.04 LTS

### 2️⃣ Configure Firewall
- Allowed HTTP traffic (Port 80)

### 3️⃣ Connect via SSH
Used browser-based SSH from Google Cloud Console.

### 4️⃣ Install Nginx
```bash
sudo apt update
sudo apt install nginx -y
