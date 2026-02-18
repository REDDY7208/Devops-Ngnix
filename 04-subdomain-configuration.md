# Subdomain Configuration Guide

## Overview
This guide covers complete subdomain configuration from DNS setup to Nginx configuration, SSL certificate generation, and testing. Follow each step and test before proceeding.

---

## What is a Subdomain?

A subdomain is a prefix added to your main domain:
- Main domain: `example.com`
- Subdomain: `blog.example.com`
- Subdomain: `api.example.com`
- Subdomain: `shop.example.com`

---

## Prerequisites

- Main domain configured and working (see 00-dns-configuration.md)
- Nginx installed (see 01-nginx-installation.md)
- EC2 instance with Elastic IP
- Access to DNS provider

---

## Common Subdomain Use Cases

| Subdomain | Purpose | Example |
|-----------|---------|---------|
| www | Main website | www.example.com |
| blog | Blog section | blog.example.com |
| api | API endpoints | api.example.com |
| shop | E-commerce | shop.example.com |
| admin | Admin panel | admin.example.com |
| dev | Development | dev.example.com |
| staging | Staging environment | staging.example.com |
| mail | Email service | mail.example.com |
| docs | Documentation | docs.example.com |

---

## Complete Subdomain Setup Flow

```
1. Plan Subdomain Structure
   ↓
2. Configure DNS Records
   ↓ Test: nslookup subdomain.example.com
3. Wait for DNS Propagation
   ↓ Test: dig subdomain.example.com
4. Create Web Directory
   ↓ Test: ls -la /var/www/subdomain
5. Create Nginx Server Block
   ↓ Test: sudo nginx -t
6. Enable Server Block
   ↓ Test: curl http://subdomain.example.com
7. Generate SSL Certificate
   ↓ Test: curl https://subdomain.example.com
8. Verify HTTPS Access
   ↓ Test: Browser access
9. Configure Application (if needed)
   ↓
10. Final Testing
```

---

## Step 1: Plan Your Subdomain Structure

### Example Structure:

```
example.com (Main website)
├── www.example.com (Main website alias)
├── blog.example.com (Blog)
├── api.example.com (API)
├── shop.example.com (E-commerce)
└── admin.example.com (Admin panel)
```

### Decide:
- Subdomain name
- Purpose/content
- Same server or different server?
- SSL certificate needed?

**Example:** We'll create `blog.example.com`

### ✅ Test Step 1:
Document your subdomain plan.

---

## Step 2: Configure DNS Records

### Option A: Point to Same IP (Same Server)

Most common - subdomain on same EC2 instance as main domain.

### AWS Route 53:

1. Go to Route 53 Console
2. Select your hosted zone
3. Click "Create record"
4. Record name: `blog`
5. Record type: `A`
6. Value: Your EC2 Elastic IP
7. TTL: `300`
8. Click "Create records"

### Cloudflare:

1. Go to Cloudflare Dashboard
2. Select your domain
3. Click "DNS"
4. Click "Add record"
5. Type: `A`
6. Name: `blog`
7. IPv4 address: Your EC2 IP
8. Proxy status: DNS only (gray cloud)
9. TTL: Auto
10. Click "Save"

### GoDaddy:

1. Go to DNS Management
2. Click "Add"
3. Type: `A`
4. Name: `blog`
5. Value: Your EC2 IP
6. TTL: `600 seconds`
7. Click "Save"

### Namecheap:

1. Go to Advanced DNS
2. Click "Add New Record"
3. Type: `A Record`
4. Host: `blog`
5. Value: Your EC2 IP
6. TTL: `Automatic`
7. Click "Save"

### ✅ Test Step 2:

Wait 2-5 minutes, then test:
```bash
nslookup blog.example.com
```

Should return your EC2 IP.

---

## Step 3: Verify DNS Propagation

### Check DNS Resolution:

```bash
# Basic check
nslookup blog.example.com

# Detailed check
dig blog.example.com

# Check with Google DNS
nslookup blog.example.com 8.8.8.8

# Check with Cloudflare DNS
nslookup blog.example.com 1.1.1.1
```

### Check Online:

Visit: https://www.whatsmydns.net/
- Enter: `blog.example.com`
- Type: `A`
- Click "Search"

Verify it shows your EC2 IP globally.

### ✅ Test Step 3:

All DNS queries return your EC2 IP address.

---

## Step 4: Create Web Directory

### Create Directory Structure:

```bash
sudo mkdir -p /var/www/blog.example.com/html
```

### Create Test Page:

```bash
sudo nano /var/www/blog.example.com/html/index.html
```

Add content:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Blog - Example.com</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 50px;
            background-color: #f0f8ff;
            text-align: center;
        }
        h1 { color: #333; }
        .info { 
            background: white; 
            padding: 20px; 
            border-radius: 10px;
            display: inline-block;
        }
    </style>
</head>
<body>
    <div class="info">
        <h1>Welcome to Blog Subdomain!</h1>
        <p>This is blog.example.com</p>
        <p>Subdomain is working correctly.</p>
    </div>
</body>
</html>
```

Save: `Ctrl+X`, `Y`, `Enter`

### Set Permissions:

```bash
sudo chown -R www-data:www-data /var/www/blog.example.com
sudo chmod -R 755 /var/www/blog.example.com
```

### ✅ Test Step 4:

Verify directory and file exist:
```bash
ls -la /var/www/blog.example.com/html/
cat /var/www/blog.example.com/html/index.html
```

---

## Step 5: Create Nginx Server Block

### Create Configuration File:

```bash
sudo nano /etc/nginx/sites-available/blog.example.com
```

### Add Configuration:

```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name blog.example.com;
    
    root /var/www/blog.example.com/html;
    index index.html index.htm index.php;
    
    # Logging
    access_log /var/log/nginx/blog.example.com.access.log;
    error_log /var/log/nginx/blog.example.com.error.log;
    
    # Main location
    location / {
        try_files $uri $uri/ =404;
    }
    
    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    # Deny access to hidden files
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }
}
```

Save: `Ctrl+X`, `Y`, `Enter`

### ✅ Test Step 5:

Test Nginx configuration:
```bash
sudo nginx -t
```

Should show: "syntax is ok" and "test is successful"

---

## Step 6: Enable Server Block

### Create Symbolic Link:

```bash
sudo ln -s /etc/nginx/sites-available/blog.example.com /etc/nginx/sites-enabled/
```

### Verify Link Created:

```bash
ls -la /etc/nginx/sites-enabled/ | grep blog
```

### Reload Nginx:

```bash
sudo systemctl reload nginx
```

### Check Nginx Status:

```bash
sudo systemctl status nginx
```

Should show "active (running)"

### ✅ Test Step 6:

Test HTTP access:
```bash
curl http://blog.example.com
```

Should return your HTML content.

---

## Step 7: Test HTTP Access

### Test from Command Line:

```bash
# Test subdomain
curl http://blog.example.com

# Test with headers
curl -I http://blog.example.com

# Test DNS and HTTP
curl -v http://blog.example.com
```

### Test in Browser:

Open browser and visit:
```
http://blog.example.com
```

Should see your test page: "Welcome to Blog Subdomain!"

### ✅ Test Step 7:

Subdomain loads successfully over HTTP.

---

## Step 8: Generate SSL Certificate

### Install Certbot (if not installed):

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx -y
```

### Generate Certificate for Subdomain:

```bash
sudo certbot --nginx -d blog.example.com
```

### Interactive Prompts:

1. **Email address:** Enter your email
2. **Terms of Service:** Type `A` (Agree)
3. **Share email:** Type `N` or `Y`
4. **Redirect HTTP to HTTPS:** Type `2` (Redirect)

### Certificate Generated:

```
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/blog.example.com/fullchain.pem
Key is saved at: /etc/letsencrypt/live/blog.example.com/privkey.pem
```

### ✅ Test Step 8:

Verify certificate:
```bash
sudo certbot certificates | grep blog.example.com
```

---

## Step 9: Verify HTTPS Access

### Test HTTPS from Command Line:

```bash
# Test HTTPS
curl https://blog.example.com

# Test with headers
curl -I https://blog.example.com

# Test SSL certificate
openssl s_client -connect blog.example.com:443 -servername blog.example.com
```

### Test in Browser:

Open browser and visit:
```
https://blog.example.com
```

Should see:
- Padlock icon (secure connection)
- Your test page loads
- Certificate is valid

### ✅ Test Step 9:

HTTPS works correctly with valid SSL certificate.

---

## Step 10: Multiple Subdomains Setup

### Create Multiple Subdomains:

**Example: api.example.com**

### DNS Configuration:

Add A record for `api` pointing to your EC2 IP.

### Create Directory:

```bash
sudo mkdir -p /var/www/api.example.com/html
sudo nano /var/www/api.example.com/html/index.html
```

Add content:
```html
<!DOCTYPE html>
<html>
<head>
    <title>API - Example.com</title>
</head>
<body>
    <h1>API Subdomain</h1>
    <p>This is api.example.com</p>
</body>
</html>
```

Set permissions:
```bash
sudo chown -R www-data:www-data /var/www/api.example.com
sudo chmod -R 755 /var/www/api.example.com
```

### Create Nginx Configuration:

```bash
sudo nano /etc/nginx/sites-available/api.example.com
```

Add:
```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name api.example.com;
    
    root /var/www/api.example.com/html;
    index index.html index.htm;
    
    access_log /var/log/nginx/api.example.com.access.log;
    error_log /var/log/nginx/api.example.com.error.log;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

Enable and reload:
```bash
sudo ln -s /etc/nginx/sites-available/api.example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Generate SSL:
```bash
sudo certbot --nginx -d api.example.com
```

### ✅ Test Step 10:

Test all subdomains:
```bash
curl https://blog.example.com
curl https://api.example.com
```

---

## Step 11: Wildcard Subdomain (Advanced)

### What is Wildcard?

Matches any subdomain: `*.example.com`
- `anything.example.com` works
- `test.example.com` works
- `xyz.example.com` works

### DNS Configuration:

Add wildcard A record:
- Type: `A`
- Name: `*`
- Value: Your EC2 IP

### Nginx Configuration:

```bash
sudo nano /etc/nginx/sites-available/wildcard.example.com
```

Add:
```nginx
server {
    listen 80;
    listen [::]:80;
    
    server_name *.example.com;
    
    root /var/www/wildcard;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

Create directory:
```bash
sudo mkdir -p /var/www/wildcard
sudo nano /var/www/wildcard/index.html
```

Add:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Wildcard Subdomain</title>
</head>
<body>
    <h1>Wildcard Subdomain Works!</h1>
    <p>Any subdomain will show this page.</p>
</body>
</html>
```

Enable:
```bash
sudo chown -R www-data:www-data /var/www/wildcard
sudo chmod -R 755 /var/www/wildcard
sudo ln -s /etc/nginx/sites-available/wildcard.example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Wildcard SSL Certificate:

```bash
sudo certbot certonly --manual --preferred-challenges dns -d "*.example.com" -d example.com
```

Follow DNS TXT record instructions.

### ✅ Test Step 11:

Test random subdomains:
```bash
curl http://test123.example.com
curl http://anything.example.com
```

---

## Step 12: Subdomain with Different Application

### Example: WordPress on blog.example.com

### Install PHP:

```bash
sudo apt update
sudo apt install php-fpm php-mysql -y
```

### Update Nginx Configuration:

```bash
sudo nano /etc/nginx/sites-available/blog.example.com
```

Update to:
```nginx
server {
    listen 80;
    server_name blog.example.com;
    
    root /var/www/blog.example.com/html;
    index index.php index.html index.htm;
    
    access_log /var/log/nginx/blog.example.com.access.log;
    error_log /var/log/nginx/blog.example.com.error.log;
    
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
    
    location ~ /\.ht {
        deny all;
    }
}
```

Test and reload:
```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## Step 13: Subdomain with Reverse Proxy

### Example: Node.js app on api.example.com:3000

### Nginx Configuration:

```bash
sudo nano /etc/nginx/sites-available/api.example.com
```

Add:
```nginx
server {
    listen 80;
    server_name api.example.com;
    
    access_log /var/log/nginx/api.example.com.access.log;
    error_log /var/log/nginx/api.example.com.error.log;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable and reload:
```bash
sudo ln -s /etc/nginx/sites-available/api.example.com /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### ✅ Test Step 13:

Test reverse proxy:
```bash
curl http://api.example.com
```

---

## Step 14: Subdomain Management

### List All Configured Subdomains:

```bash
ls -la /etc/nginx/sites-available/
ls -la /etc/nginx/sites-enabled/
```

### Check Subdomain Configuration:

```bash
sudo nginx -T | grep server_name
```

### View Subdomain Logs:

```bash
# Access logs
sudo tail -f /var/log/nginx/blog.example.com.access.log

# Error logs
sudo tail -f /var/log/nginx/blog.example.com.error.log
```

### Test Specific Subdomain:

```bash
curl -I http://blog.example.com
curl -I https://blog.example.com
```

---

## Step 15: Subdomain SSL Certificate Management

### List All Certificates:

```bash
sudo certbot certificates
```

### Renew All Certificates:

```bash
sudo certbot renew
```

### Renew Specific Subdomain:

```bash
sudo certbot renew --cert-name blog.example.com
```

### Add Subdomain to Existing Certificate:

```bash
sudo certbot --nginx -d example.com -d www.example.com -d blog.example.com
```

---

## Troubleshooting

### Subdomain Not Resolving:

Check DNS:
```bash
nslookup blog.example.com
dig blog.example.com
```

Wait for DNS propagation (5-60 minutes).

### 404 Error:

Check web root exists:
```bash
ls -la /var/www/blog.example.com/html/
```

Check Nginx configuration:
```bash
sudo nginx -t
```

### 502 Bad Gateway:

Check application is running:
```bash
sudo systemctl status nginx
```

Check logs:
```bash
sudo tail -f /var/log/nginx/blog.example.com.error.log
```

### SSL Certificate Error:

Regenerate certificate:
```bash
sudo certbot --nginx -d blog.example.com --force-renewal
```

### Permission Denied:

Fix permissions:
```bash
sudo chown -R www-data:www-data /var/www/blog.example.com
sudo chmod -R 755 /var/www/blog.example.com
```

---

## Complete Subdomain Checklist

### DNS Configuration:
✅ A record created for subdomain
✅ DNS propagation complete
✅ nslookup returns correct IP

### Nginx Configuration:
✅ Web directory created
✅ Server block configured
✅ Symbolic link created
✅ Nginx configuration valid
✅ Nginx reloaded

### SSL Configuration:
✅ SSL certificate generated
✅ HTTPS redirect configured
✅ Certificate auto-renewal enabled

### Testing:
✅ HTTP access works
✅ HTTPS access works
✅ Browser shows secure connection
✅ Application/content loads correctly

---

## Subdomain Examples Summary

### Static Website:
```
blog.example.com → /var/www/blog.example.com/html
```

### PHP Application:
```
shop.example.com → /var/www/shop.example.com/html (with PHP-FPM)
```

### Reverse Proxy:
```
api.example.com → http://localhost:3000
```

### Wildcard:
```
*.example.com → /var/www/wildcard
```

---

## Best Practices

1. **Use descriptive subdomain names**
   - blog.example.com (good)
   - b.example.com (bad)

2. **Separate logs per subdomain**
   - Easier troubleshooting
   - Better analytics

3. **Individual SSL certificates**
   - Or use wildcard certificate
   - Easier management

4. **Consistent directory structure**
   ```
   /var/www/
   ├── example.com/
   ├── blog.example.com/
   ├── api.example.com/
   └── shop.example.com/
   ```

5. **Document your subdomains**
   - Keep list of all subdomains
   - Note their purpose
   - Track SSL expiry dates

---

## Next Steps

After subdomain configuration:
- Monitor subdomain traffic
- Set up analytics
- Configure backups
- Implement security measures
- Regular SSL renewal checks

---

## Subdomain Configuration Complete!

Your subdomains are now fully configured with DNS, Nginx, and SSL certificates. Each subdomain can host different applications or content independently.
