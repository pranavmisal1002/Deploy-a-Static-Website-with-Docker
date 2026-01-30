# 🚀 Deploy a Static Website with Docker (on AWS EC2)

This project demonstrates how to deploy a simple **static website (HTML/CSS)** using **Docker** on an **AWS EC2 instance**.  
You will create a Docker image using a `Dockerfile`, run it inside a container, and access the website using the EC2 **Public IP address**.

## 📌 Project Objective

- Create a static **HTML/CSS** website
- Containerize the website using **Docker**
- Deploy it on an **AWS EC2 instance**
- Access it via browser using the **EC2 Public IP**

## ✅ Prerequisites

- AWS Account
- One EC2 instance (**Ubuntu recommended**)
- SSH access to EC2
- Basic Docker knowledge

## ✅ Step-by-Step Deployment Guide

### Step 1: Launch an EC2 Instance

1. Go to **AWS Console** → **EC2** → **Launch Instance**
2. Select **Ubuntu**
3. Configure **Security Group inbound rules**:
   - ✅ **SSH (22)** — Your IP
   - ✅ **HTTP (80)** — Anywhere (`0.0.0.0/0`)

### Step 2: Connect to EC2

Connect to your EC2 instance using SSH:

```bash
ssh -i <your-key.pem> ubuntu@<EC2_PUBLIC_IP>
```
### Step 3: Update the EC2 Instance

Update and upgrade the packages on the EC2 instance:

```bash
sudo apt update -y
sudo apt upgrade -y
```

### Step 4: Install Docker

Install Docker on the EC2 instance:

```bash
sudo apt install docker.io -y
```
Enable and start Docker service:
```bash
sudo systemctl enable docker
sudo systemctl start docker
```
Check Docker status:
```bash
sudo systemctl status docker
```
### Step 5: Clone the Project Template

You can use this project template from GitHub **or** any static website template from the internet.

Example (clone repository):

```bash
git clone <YOUR_GITHUB_REPO_URL>
```
```bash
cd <PROJECT_FOLDER>
```
✅ **Note:** If you use another template, make sure the `Dockerfile` matches the correct HTML folder location.

### Step 6: Create a Dockerfile

Create a `Dockerfile` inside the project directory:

```bash
nano Dockerfile
```
Paste the following content into the `Dockerfile`:

```dockerfile
FROM nginx:stable-alpine3.23-perl
WORKDIR /opt
RUN apk update && apk add unzip
ADD https://templatemo.com/download/templatemo_607_glass_admin .
RUN mv templatemo_607_glass_admin templatemo_607_glass_admin.zip && unzip templatemo_607_glass_admin.zip
RUN cp -rf templatemo_607_glass_admin/* /usr/share/nginx/html/
EXPOSE 80
```

Save and exit the file:

- Press `CTRL + O` → `Enter` (Save)
- Press `CTRL + X` (Exit)

### Step 7: Build Docker Image

Build the Docker image:

```bash
sudo docker build -t static-website:v1 .
```
Check Docker images:
```bash
sudo docker images
```
### Step 8: Run Docker Container

Run the Docker container:

```bash
sudo docker run -d -p 80:80 static-website:v1
```
Check running containers:
```bash
sudo docker ps
```
### Step 9: Access the Website

Open your browser and visit:

```text
http://<EC2_PUBLIC_IP>

```
🎉 **Your static website is now deployed successfully using Docker!**

## ✅ Useful Docker Commands

Stop container:

```bash
sudo docker stop <container_id>
```
Remove container:
```bash
sudo docker rm <container_id>
```
Remove image:
```bash
sudo docker rmi static-website:v1
```
---

