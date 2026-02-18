# Nginx Installation on Ubuntu EC2

## Overview
This guide covers the complete installation of Nginx web server on Ubuntu EC2 instance.

---

## Prerequisites

- Ubuntu EC2 instance (20.04, 22.04, or 24.04)
- SSH access to the instance
- Sudo privileges
- Security group with ports 80 and 443 open

---

## Step 1: Connect to EC2 Instance

Connect via SSH:
```bash
ssh -i /path/to/your-key.pem ubuntu@your-ec2-public-ip
```

---

## Step 2: Update System Packages

Update package list:
```bash
sudo apt update
```

Upgrade existing packages:
```bash
sudo apt upgrade -y
```

---

## Step 3: Install Nginx

Install Nginx using apt:
```bash
sudo apt install nginx -y
```

Verify installation:
```bash
nginx -v
```

---

## Step 4: Start Nginx Service

Start Nginx:
```bash
sudo systemctl start nginx
```

Enable Nginx to start on boot:
```bash
sudo systemctl enable nginx
```

Check Nginx status:
```bash
sudo systemctl status nginx
```

Expected output: "active (running)" in green

---

## Step 5: Configure AWS Security Group

### Via AWS Console:
1. Go to EC2 Console
2. Select your instance
3. Click Security tab
4. Click on Security Group link
5. Click "Edit inbound rules"
6. Add rules:

| Type  | Protocol | Port | Source      |
|-------|----------|------|-------------|
| HTTP  | TCP      | 80   | 0.0.0.0/0   |
| HTTPS | TCP      | 443  | 0.0.0.0/0   |

7. Click "Save rules"

---

## Step 6: Configure UFW Firewall

Check firewall status:
```bash
sudo ufw status
```

Allow Nginx through firewall:
```bash
sudo ufw allow 'Nginx Full'
```

Enable firewall if inactive:
```bash
sudo ufw enable
```

Verify firewall rules:
```bash
sudo ufw status
```

---

## Step 7: Verify Installation

Test from command line:
```bash
curl http://localhost
```

Test from browser:
```
http://your-ec2-public-ip
```

You should see: "Welcome to nginx!" page

---

## Step 8: Important File Locations

| Item | Location |
|------|----------|
| Main config | `/etc/nginx/nginx.conf` |
| Sites available | `/etc/nginx/sites-available/` |
| Sites enabled | `/etc/nginx/sites-enabled/` |
| Default config | `/etc/nginx/sites-available/default` |
| Web root | `/var/www/html/` |
| Access log | `/var/log/nginx/access.log` |
| Error log | `/var/log/nginx/error.log` |

---

## Step 9: Basic Nginx Commands

Start Nginx:
```bash
sudo systemctl start nginx
```

Stop Nginx:
```bash
sudo systemctl stop nginx
```

Restart Nginx:
```bash
sudo systemctl restart nginx
```

Reload configuration:
```bash
sudo systemctl reload nginx
```

Test configuration:
```bash
sudo nginx -t
```

Check version:
```bash
nginx -v
```

---

## Step 10: Create Custom Web Page

Remove default page:
```bash
sudo rm /var/www/html/index.nginx-debian.html
```

Create new index page:
```bash
sudo nano /var/www/html/index.html
```

Add content:
```html
<!DOCTYPE html>
<html>
<head>
    <title>My Ubuntu Server</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 50px;
            background-color: #f4f4f4;
            text-align: center;
        }
        h1 { color: #333; }
    </style>
</head>
<body>
    <h1>Welcome to Nginx on Ubuntu EC2!</h1>
    <p>Server is running successfully.</p>
</body>
</html>
```

Save: `Ctrl+X`, then `Y`, then `Enter`

Set permissions:
```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

---

## Step 11: Configure Server Block

Create new site configuration:
```bash
sudo nano /etc/nginx/sites-available/mysite
```

Add configuration:
```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name your-domain.com www.your-domain.com;
    
    root /var/www/mysite;
    index index.html index.htm;
    
    location / {
        try_files $uri $uri/ =404;
    }
    
    access_log /var/log/nginx/mysite_access.log;
    error_log /var/log/nginx/mysite_error.log;
}
```

Save and exit.

Create web root:
```bash
sudo mkdir -p /var/www/mysite
```

Create index page:
```bash
sudo nano /var/www/mysite/index.html
```

Add content:
```html
<!DOCTYPE html>
<html>
<head>
    <title>My Site</title>
</head>
<body>
    <h1>My Custom Site is Working!</h1>
</body>
</html>
```

Set permissions:
```bash
sudo chown -R www-data:www-data /var/www/mysite
sudo chmod -R 755 /var/www/mysite
```

Enable the site:
```bash
sudo ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/
```

Disable default site (optional):
```bash
sudo unlink /etc/nginx/sites-enabled/default
```

Test configuration:
```bash
sudo nginx -t
```

Reload Nginx:
```bash
sudo systemctl reload nginx
```

---

## Step 12: Verify Server Block

Test your domain:
```bash
curl http://your-domain.com
```

Or visit in browser:
```
http://your-domain.com
```

---

## Troubleshooting

### Check Nginx status:
```bash
sudo systemctl status nginx
```

### View error logs:
```bash
sudo tail -f /var/log/nginx/error.log
```

### Check port 80:
```bash
sudo ss -tlnp | grep :80
```

### Test configuration:
```bash
sudo nginx -t
```

### Restart if needed:
```bash
sudo systemctl restart nginx
```

### Fix permissions:
```bash
sudo chown -R www-data:www-data /var/www
sudo chmod -R 755 /var/www
```

---

## Maintenance

Update Nginx:
```bash
sudo apt update
sudo apt upgrade nginx -y
```

Backup configuration:
```bash
sudo tar -czf nginx-backup-$(date +%Y%m%d).tar.gz /etc/nginx/
```

---

## Next Steps

After installation is complete, proceed to:
- **02-ssl-certificate-generation.md** - Set up HTTPS with SSL certificates
- **03-ssl-certificate-renewal.md** - Configure automatic certificate renewal

---

## Installation Complete!

Your Nginx server is now installed and running on Ubuntu EC2.
