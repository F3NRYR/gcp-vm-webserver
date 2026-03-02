# gcp-vm-webserver
Deploying a web server on Google Cloud using Compute Engine

# 🚀 GCP VM Web Server Project

## 📌 Project Overview

In this project, I deployed a Linux virtual machine on Google Cloud using Compute Engine and configured it to host a simple static website using Nginx.

This project demonstrates foundational cloud engineering skills including:

- Creating and configuring a Virtual Machine
- Connecting via SSH
- Installing software using Linux package manager
- Managing system services
- Configuring firewall rules
- Public IP configuration
- Verifying web server deployment via browser

---

## 🏗️ Architecture

User → Internet → Firewall Rule (Port 80) → Compute Engine VM → Nginx → Static HTML Page

(Insert architecture diagram image here later)

---

## 🛠️ Services Used

- Google Cloud Platform (GCP)
- Compute Engine
- Ubuntu 22.04 LTS
- Nginx
- Linux Terminal
- SSH

---

## ⚙️ Deployment Steps


## 💰 Step 0 – Budget Configuration (Cost Control)

Before creating any cloud resources, I configured a billing budget in Google Cloud to prevent unexpected charges.

## Actions Taken:

1. Navigated to:
   Billing → Budgets & Alerts
2. Created a new budget for the project
3. Set a low spending threshold
4. Enabled email alerts for cost monitoring

📸 Screenshot:
![Cost Control](screenshots/0-budget-alert.png)


### 1️⃣ Step 1 – Create Virtual Machine Instance

- Navigated to Compute Engine → VM Instances
- Created a new VM
- Selected:
  - Machine type: e2-micro
  - Region: (free tier eligible region)
  - OS: Ubuntu 22.04 LTS
- Allowed HTTP traffic

📸 Screenshots:
![VM Running](screenshots/1.1.png)
![VM Running](screenshots/1.2.png)
![VM Running](screenshots/1.3.png)
![VM Running](screenshots/1.4-vm-running.png)

### 2️⃣ Step 2 - Connect via SSH
Connected to the instance using the browser-based SSH terminal.

Verified environment with:
-ls
-pwd
-whoami

📸 Screenshot:
![SSH Connection](screenshots/2-ssh-connected.png)

### 3️⃣ Step 3 - Install Nginx

Updated package list:

-sudo apt update

📸 Screenshot:
![Package Update](screenshots/3.1.png)

Installed Nginx:

-sudo apt install nginx -y

📸 Screenshot:
![Nginx Install](screenshots/3.2.png)

Verified service status:

-systemctl status nginx

Confirmed service was active and running.

📸 Screenshot:
![Nginx Status](screenshots/3.3.png)


### 🌐 Step 4 – Verify Web Server

Copied the external IP address of the VM and accessed it via browser.

The Nginx default page loaded successfully.

📸 Screenshot:
![Nginx Browser](screenshots/4-test-website.png)


### 🎨 Step 5 - Custom Web Page Deployment

After confirming the default Nginx page was working, I replaced it with a custom HTML page to demonstrate control over the web server content.

## Steps Performed:

1. Navigated to the web root directory:
  -cd /var/www/html
2. Edited the default index file:
  -sudo nano /var/www/html/index.html
3. Replaced the content with:
   ```html
    <h1>Franz Mendy - Cloud Engineering Portfolio</h1>
    <p>This website is hosted on Google Cloud Compute Engine.</p>
4. Saved changes and refreshed the browser to verify deployment:

📸 Screenshot:
![Custom Web Page](screenshots/5-custom-website.png)


### Final Step - Stop the VM Instance

Stopped the VM instance to avoid unnecessary charges.

📸 Screenshot:
![Stopped VM](screenshots/6-stop-vm.png)


## 🧠 What I Demonstrated:

- How cloud virtual machines work
- How to connect to remote servers
- Basic Linux command usage
- How services are managed in Linux
- How to deploy a simple web server in the cloud
- How to Configure a custom HTML page
- Budgeting
- Cost Control

---

## 💡 Future Improvements

- Set up HTTPS with SSL
- Use Infrastructure as Code (Terraform)
- Automate deployment with scripts

---

## ✅ Project Status

Completed – VM stopped to avoid unnecessary cloud charges.**
