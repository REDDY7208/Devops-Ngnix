# SSL Certificate Generation with Let's Encrypt

## Overview
This guide covers SSL/TLS certificate generation using Let's Encrypt and Certbot for your Nginx server on Ubuntu.

---

## Prerequisites

- Nginx installed and running (see 01-nginx-installation.md)
- Domain name pointing to your EC2 public IP
- Port 80 and 443 open in security group
- Server block configured for your domain

---

## Step 1: Verify Domain DNS

Before generating certificates, ensure your domain points to your EC2 IP.

Check DNS resolution:
```bash
nslookup your-domain.com
```

Or:
```bash
dig your-domain.com
```

The IP should match your EC2 public IP.

---

## Step 2: Install Certbot

Update package list:
```bash
sudo apt update
```

Install Certbot and Nginx plugin:
```bash
sudo apt install certbot python3-certbot-nginx -y
```

Verify installation:
```bash
certbot --version
```

---

## Step 3: Verify Nginx Configuration

Ensure your server block is configured correctly:
```bash
sudo nano /etc/nginx/sites-available/mysite
```

Must have `server_name` directive:
```nginx
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;
    # ... rest of configuration
}
```

Test Nginx configuration:
```bash
sudo nginx -t
```

Reload if needed:
```bash
sudo systemctl reload nginx
```

---

## Step 4: Generate SSL Certificate

Run Certbot with Nginx plugin:
```bash
sudo certbot --nginx -d your-domain.com -d www.your-domain.com
```

### Interactive Prompts:

**1. Enter email address:**
```
Enter email address (used for urgent renewal and security notices)
```
Enter your valid email address.

**2. Agree to Terms of Service:**
```
Please read the Terms of Service at https://letsencrypt.org/documents/LE-SA-v1.3-September-21-2022.pdf
(A)gree/(C)ancel:
```
Type `A` and press Enter.

**3. Share email (optional):**
```
Would you be willing to share your email address with EFF?
(Y)es/(N)o:
```
Type `N` or `Y` based on preference.

**4. Redirect HTTP to HTTPS:**
```
Please choose whether or not to redirect HTTP traffic to HTTPS
1: No redirect
2: Redirect - Make all requests redirect to secure HTTPS access
```
Type `2` and press Enter (recommended).

---

## Step 5: Verify Certificate Installation

Check certificate details:
```bash
sudo certbot certificates
```

Expected output:
```
Certificate Name: your-domain.com
  Domains: your-domain.com www.your-domain.com
  Expiry Date: [date] (VALID: 89 days)
  Certificate Path: /etc/letsencrypt/live/your-domain.com/fullchain.pem
  Private Key Path: /etc/letsencrypt/live/your-domain.com/privkey.pem
```

---

## Step 6: Test HTTPS Access

Test from command line:
```bash
curl https://your-domain.com
```

Test in browser:
```
https://your-domain.com
```

You should see:
- Padlock icon in browser
- "Connection is secure"
- Your website loads over HTTPS

---

## Step 7: Verify Nginx Configuration Changes

Certbot automatically modifies your Nginx configuration.

View updated configuration:
```bash
sudo cat /etc/nginx/sites-available/mysite
```

You'll see added SSL configuration:
```nginx
server {
    server_name your-domain.com www.your-domain.com;
    
    root /var/www/mysite;
    index index.html index.htm;
    
    location / {
        try_files $uri $uri/ =404;
    }

    listen [::]:443 ssl ipv6only=on;
    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}

server {
    if ($host = www.your-domain.com) {
        return 301 https://$host$request_uri;
    }

    if ($host = your-domain.com) {
        return 301 https://$host$request_uri;
    }

    listen 80;
    listen [::]:80;
    server_name your-domain.com www.your-domain.com;
    return 404;
}
```

---

## Step 8: Test SSL Configuration

Test SSL certificate:
```bash
sudo certbot certificates
```

Test Nginx configuration:
```bash
sudo nginx -t
```

Check SSL with OpenSSL:
```bash
openssl s_client -connect your-domain.com:443 -servername your-domain.com
```

---

## Step 9: Check Certificate Files

Certificate location:
```bash
sudo ls -la /etc/letsencrypt/live/your-domain.com/
```

Files created:
- `cert.pem` - Server certificate
- `chain.pem` - Certificate chain
- `fullchain.pem` - Certificate + chain (used by Nginx)
- `privkey.pem` - Private key (used by Nginx)

---

## Step 10: Test SSL Rating

Test your SSL configuration online:
```
https://www.ssllabs.com/ssltest/analyze.html?d=your-domain.com
```

You should get an A or A+ rating.

---

## Generate Certificate for Multiple Domains

For multiple domains on same server:
```bash
sudo certbot --nginx -d domain1.com -d www.domain1.com -d domain2.com -d www.domain2.com
```

---

## Generate Wildcard Certificate

For wildcard certificates (*.your-domain.com):
```bash
sudo certbot certonly --manual --preferred-challenges dns -d "*.your-domain.com" -d your-domain.com
```

Follow DNS TXT record instructions provided by Certbot.

---

## Certificate Information

View all certificates:
```bash
sudo certbot certificates
```

View certificate expiry:
```bash
sudo certbot certificates | grep "Expiry Date"
```

---

## Troubleshooting

### Error: Port 80 not accessible
Check security group allows port 80:
```bash
sudo ufw status
```

### Error: Domain not resolving
Verify DNS:
```bash
nslookup your-domain.com
```

### Error: Nginx configuration invalid
Test configuration:
```bash
sudo nginx -t
```

### Certificate generation failed
Check Nginx is running:
```bash
sudo systemctl status nginx
```

View Certbot logs:
```bash
sudo tail -f /var/log/letsencrypt/letsencrypt.log
```

### Revoke certificate if needed:
```bash
sudo certbot revoke --cert-path /etc/letsencrypt/live/your-domain.com/cert.pem
```

Delete certificate:
```bash
sudo certbot delete --cert-name your-domain.com
```

---

## Manual Certificate Installation

If you need to manually configure SSL in Nginx:

Edit your site configuration:
```bash
sudo nano /etc/nginx/sites-available/mysite
```

Add SSL configuration:
```nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    
    server_name your-domain.com www.your-domain.com;
    
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/live/your-domain.com/chain.pem;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    root /var/www/mysite;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    listen [::]:80;
    server_name your-domain.com www.your-domain.com;
    return 301 https://$host$request_uri;
}
```

Test and reload:
```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## Security Best Practices

Enable HTTP/2:
```nginx
listen 443 ssl http2;
```

Add security headers:
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
```

---

## Next Steps

After certificate generation, proceed to:
- **03-ssl-certificate-renewal.md** - Set up automatic certificate renewal

---

## SSL Certificate Generation Complete!

Your website is now secured with HTTPS using Let's Encrypt SSL certificate.
