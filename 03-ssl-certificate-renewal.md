# SSL Certificate Renewal with Let's Encrypt

## Overview
This guide covers automatic and manual SSL certificate renewal for Let's Encrypt certificates on Ubuntu.

---

## Prerequisites

- SSL certificate already generated (see 02-ssl-certificate-generation.md)
- Certbot installed
- Nginx running with SSL configured

---

## Understanding Certificate Expiry

Let's Encrypt certificates:
- Valid for 90 days
- Should be renewed every 60 days
- Certbot auto-renews certificates before expiry

---

## Step 1: Check Certificate Expiry

View certificate details:
```bash
sudo certbot certificates
```

Output shows:
```
Certificate Name: your-domain.com
  Domains: your-domain.com www.your-domain.com
  Expiry Date: 2026-05-18 10:30:00+00:00 (VALID: 89 days)
  Certificate Path: /etc/letsencrypt/live/your-domain.com/fullchain.pem
  Private Key Path: /etc/letsencrypt/live/your-domain.com/privkey.pem
```

Check specific certificate expiry:
```bash
sudo openssl x509 -noout -dates -in /etc/letsencrypt/live/your-domain.com/cert.pem
```

---

## Step 2: Test Renewal Process

Perform a dry run (test without actual renewal):
```bash
sudo certbot renew --dry-run
```

Expected output:
```
Congratulations, all simulated renewals succeeded:
  /etc/letsencrypt/live/your-domain.com/fullchain.pem (success)
```

If successful, automatic renewal is configured correctly.

---

## Step 3: Verify Automatic Renewal Timer

Certbot installs a systemd timer for automatic renewal.

Check timer status:
```bash
sudo systemctl status certbot.timer
```

Expected output:
```
● certbot.timer - Run certbot twice daily
     Loaded: loaded
     Active: active (waiting)
```

List timer details:
```bash
sudo systemctl list-timers | grep certbot
```

---

## Step 4: Check Renewal Configuration

View renewal configuration:
```bash
sudo cat /etc/letsencrypt/renewal/your-domain.com.conf
```

Output shows:
```
[renewalparams]
account = [account-id]
authenticator = nginx
installer = nginx
server = https://acme-v02.api.letsencrypt.org/directory
```

---

## Step 5: Manual Certificate Renewal

Renew all certificates:
```bash
sudo certbot renew
```

Renew specific certificate:
```bash
sudo certbot renew --cert-name your-domain.com
```

Force renewal (even if not due):
```bash
sudo certbot renew --force-renewal
```

---

## Step 6: Renewal with Nginx Reload

Renew and reload Nginx automatically:
```bash
sudo certbot renew --deploy-hook "systemctl reload nginx"
```

This ensures Nginx uses the new certificate immediately.

---

## Step 7: Configure Renewal Hooks

Edit renewal configuration:
```bash
sudo nano /etc/letsencrypt/renewal/your-domain.com.conf
```

Add hooks at the end:
```
[renewalparams]
# ... existing configuration ...

# Run before renewal
pre_hook = systemctl stop nginx

# Run after successful renewal
post_hook = systemctl start nginx

# Run after renewal (success or failure)
deploy_hook = systemctl reload nginx
```

Save and exit.

---

## Step 8: Test Renewal with Hooks

Test renewal with hooks:
```bash
sudo certbot renew --dry-run
```

Verify hooks execute correctly.

---

## Step 9: Set Up Email Notifications

Certbot sends email notifications to the address provided during certificate generation.

Update email address:
```bash
sudo certbot update_account --email new-email@example.com
```

---

## Step 10: Monitor Renewal Logs

View renewal logs:
```bash
sudo tail -f /var/log/letsencrypt/letsencrypt.log
```

View recent renewal attempts:
```bash
sudo grep "renew" /var/log/letsencrypt/letsencrypt.log
```

---

## Automatic Renewal Schedule

Certbot timer runs twice daily:
- Checks if certificates need renewal
- Renews certificates expiring within 30 days
- Reloads Nginx if renewal successful

View timer schedule:
```bash
sudo systemctl list-timers certbot.timer
```

---

## Manual Renewal Commands

Renew all certificates:
```bash
sudo certbot renew
```

Renew with verbose output:
```bash
sudo certbot renew --verbose
```

Renew specific domain:
```bash
sudo certbot renew --cert-name your-domain.com
```

Force renewal:
```bash
sudo certbot renew --force-renewal
```

Quiet mode (no output):
```bash
sudo certbot renew --quiet
```

---

## Renewal Troubleshooting

### Check timer is active:
```bash
sudo systemctl status certbot.timer
```

### Enable timer if inactive:
```bash
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer
```

### Test renewal manually:
```bash
sudo certbot renew --dry-run
```

### Check Nginx is running:
```bash
sudo systemctl status nginx
```

### View error logs:
```bash
sudo tail -50 /var/log/letsencrypt/letsencrypt.log
```

### Restart timer:
```bash
sudo systemctl restart certbot.timer
```

---

## Renewal Failure Recovery

If renewal fails:

1. Check certificate status:
```bash
sudo certbot certificates
```

2. Test renewal:
```bash
sudo certbot renew --dry-run
```

3. Check Nginx configuration:
```bash
sudo nginx -t
```

4. Manually renew:
```bash
sudo certbot renew --force-renewal
```

5. Check logs:
```bash
sudo tail -100 /var/log/letsencrypt/letsencrypt.log
```

---

## Create Custom Renewal Script

Create renewal script:
```bash
sudo nano /usr/local/bin/renew-certificates.sh
```

Add content:
```bash
#!/bin/bash

# Renew certificates
certbot renew --quiet

# Reload Nginx if renewal successful
if [ $? -eq 0 ]; then
    systemctl reload nginx
    echo "$(date): Certificate renewed successfully" >> /var/log/cert-renewal.log
else
    echo "$(date): Certificate renewal failed" >> /var/log/cert-renewal.log
fi
```

Make executable:
```bash
sudo chmod +x /usr/local/bin/renew-certificates.sh
```

Test script:
```bash
sudo /usr/local/bin/renew-certificates.sh
```

---

## Set Up Custom Cron Job (Optional)

Edit crontab:
```bash
sudo crontab -e
```

Add daily renewal check at 2 AM:
```
0 2 * * * /usr/local/bin/renew-certificates.sh
```

Or twice daily (2 AM and 2 PM):
```
0 2,14 * * * /usr/local/bin/renew-certificates.sh
```

Save and exit.

---

## Verify Renewal History

Check when certificates were last renewed:
```bash
sudo certbot certificates
```

View renewal logs:
```bash
sudo grep "Cert is due for renewal" /var/log/letsencrypt/letsencrypt.log
```

View successful renewals:
```bash
sudo grep "Congratulations" /var/log/letsencrypt/letsencrypt.log
```

---

## Renewal Best Practices

1. Keep Certbot updated:
```bash
sudo apt update
sudo apt upgrade certbot python3-certbot-nginx -y
```

2. Monitor certificate expiry regularly:
```bash
sudo certbot certificates
```

3. Test renewal process monthly:
```bash
sudo certbot renew --dry-run
```

4. Check logs for errors:
```bash
sudo tail -f /var/log/letsencrypt/letsencrypt.log
```

5. Ensure timer is active:
```bash
sudo systemctl status certbot.timer
```

---

## Renewal Notifications

Certbot sends email notifications:
- 20 days before expiry
- 10 days before expiry
- 1 day before expiry

Update notification email:
```bash
sudo certbot update_account --email your-email@example.com
```

---

## Emergency Manual Renewal

If certificate expires:

1. Renew immediately:
```bash
sudo certbot renew --force-renewal
```

2. Reload Nginx:
```bash
sudo systemctl reload nginx
```

3. Verify new certificate:
```bash
sudo certbot certificates
```

4. Test HTTPS:
```bash
curl https://your-domain.com
```

---

## Disable Automatic Renewal

Stop timer:
```bash
sudo systemctl stop certbot.timer
```

Disable timer:
```bash
sudo systemctl disable certbot.timer
```

---

## Re-enable Automatic Renewal

Enable timer:
```bash
sudo systemctl enable certbot.timer
```

Start timer:
```bash
sudo systemctl start certbot.timer
```

Verify:
```bash
sudo systemctl status certbot.timer
```

---

## Monitoring Commands

Check certificate expiry:
```bash
sudo certbot certificates | grep "Expiry Date"
```

Check timer next run:
```bash
sudo systemctl list-timers certbot.timer
```

View recent logs:
```bash
sudo tail -50 /var/log/letsencrypt/letsencrypt.log
```

Test renewal:
```bash
sudo certbot renew --dry-run
```

---

## Renewal Complete!

Your SSL certificates are now configured for automatic renewal. Certbot will:
- Check certificates twice daily
- Renew certificates 30 days before expiry
- Reload Nginx automatically after renewal
- Send email notifications if renewal fails

---

## Important Notes

- Certificates renew automatically - no manual action needed
- Monitor email for renewal failure notifications
- Test renewal process monthly with `--dry-run`
- Keep Certbot updated with `apt upgrade`
- Check timer status regularly

---

## Related Documentation

- **01-nginx-installation.md** - Nginx installation guide
- **02-ssl-certificate-generation.md** - SSL certificate generation guide

---

Your SSL certificate renewal is now fully configured!
