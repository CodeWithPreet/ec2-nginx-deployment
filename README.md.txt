# AWS EC2 Nginx Website Deployment

## Overview
Deployed a simple static website on an Ubuntu EC2 instance using Nginx.

## AWS Setup
- Launched Ubuntu 22.04 LTS EC2 instance (t2.micro)
- Created Security Group allowing:
  - Port 22 (SSH)
  - Port 80 (HTTP)
- Connected via SSH using key pair (.pem)

## Commands Used

### Connect to instance
    ssh -i mykey.pem ubuntu@3.109.58.118

### Update system
    sudo apt update && sudo apt upgrade -y

### Install Nginx
    sudo apt install nginx -y

### Manage Nginx
    sudo systemctl status nginx
    sudo systemctl restart nginx
    sudo systemctl enable nginx

### System checks
    df -h      # disk usage
    free -h    # memory usage
    ps aux     # running processes

### Deploy website
    sudo nano /var/www/html/index.html
    sudo systemctl restart nginx

## Website
Accessible at: http://3.109.58.118

## Author
Your Name | Your College | Your Branch