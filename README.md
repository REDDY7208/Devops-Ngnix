# 🚀 DevOps Nginx Configuration Guide

<div align="center">

![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's%20Encrypt-003A70?style=for-the-badge&logo=letsencrypt&logoColor=white)

**Complete production-ready guide for deploying Nginx web server on AWS EC2 with SSL/TLS certificates and subdomain configuration**

[Getting Started](#-getting-started) • [Documentation](#-documentation) • [Features](#-features) • [Prerequisites](#-prerequisites)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Documentation](#-documentation)
- [Configuration Flow](#-configuration-flow)
- [DNS Providers](#-dns-providers-supported)
- [Project Structure](#-project-structure)
- [Common Use Cases](#-common-use-cases)
- [Troubleshooting](#-troubleshooting)
- [Best Practices](#-best-practices)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

This repository provides a comprehensive, step-by-step guide for setting up a production-ready Nginx web server on AWS EC2 instances. Each guide includes detailed instructions, testing procedures, and troubleshooting tips to ensure successful deployment.

### What You'll Learn

- Configure DNS records for your domain
- Install and configure Nginx web server
- Generate and manage SSL/TLS certificates with Let's Encrypt
- Set up automatic certificate renewal
- Configure multiple subdomains
- Implement security best practices

---

## ✨ Features

| Feature | Description | Status |
|---------|-------------|--------|
| 🌐 **DNS Configuration** | Complete DNS setup for all major providers | ✅ Ready |
| 🔧 **Nginx Installation** | Production-ready Nginx setup on Ubuntu | ✅ Ready |
| 🔒 **SSL/TLS Certificates** | Free SSL certificates with Let's Encrypt | ✅ Ready |
| 🔄 **Auto-Renewal** | Automated certificate renewal system | ✅ Ready |
| 🌍 **Subdomain Support** | Multiple subdomain configuration | ✅ Ready |
| 📊 **Monitoring** | Logging and monitoring setup | ✅ Ready |
| 🛡️ **Security Headers** | Security best practices included | ✅ Ready |
| 🔀 **Reverse Proxy** | Proxy configuration for applications | ✅ Ready |

---

## 📦 Prerequisites

Before starting, ensure you have:

### Required

- ✅ AWS Account with EC2 access
- ✅ Ubuntu EC2 instance (20.04, 22.04, or 24.04)
- ✅ Domain name (from any registrar)
- ✅ SSH access to your EC2 instance
- ✅ Sudo privileges on the server

### Recommended

- 🔹 Elastic IP allocated to your EC2 instance
- 🔹 Security groups configured (ports 22, 80, 443)
- 🔹 Basic Linux command line knowledge
- 🔹 Text editor familiarity (nano/vim)

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 1 vCPU | 2+ vCPU |
| **RAM** | 1 GB | 2+ GB |
| **Storage** | 8 GB | 20+ GB |
| **OS** | Ubuntu 20.04 | Ubuntu 22.04/24.04 |

---

## 🚀 Quick Start

Get up and running in 5 steps:

```bash
# 1. Connect to your EC2 instance
ssh -i your-key.pem ubuntu@your-ec2-ip

# 2. Update system packages
sudo apt update && sudo apt upgrade -y

# 3. Install Nginx
sudo apt install nginx -y

# 4. Install Certbot for SSL
sudo apt install certbot python3-certbot-nginx -y

# 5. Start Nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```

Then follow the detailed guides in order!

---

## 📚 Documentation

Complete step-by-step guides with testing procedures:

### 1️⃣ DNS Configuration
**File:** [`00-dns-configuration.md`](00-dns-configuration.md)

Configure your domain to point to your EC2 instance.

**Topics Covered:**
- Elastic IP allocation
- DNS record types (A, CNAME, MX, TXT)
- Configuration for Route 53, Cloudflare, GoDaddy, Namecheap
- DNS propagation verification
- Troubleshooting DNS issues

**Time Required:** 15-30 minutes (+ DNS propagation time)

---

### 2️⃣ Nginx Installation
**File:** [`01-nginx-installation.md`](01-nginx-installation.md)

Install and configure Nginx web server on Ubuntu.

**Topics Covered:**
- Nginx installation on Ubuntu
- Security group configuration
- UFW firewall setup
- Server block configuration
- Custom web pages
- Basic Nginx commands

**Time Required:** 15-20 minutes

---

### 3️⃣ SSL Certificate Generation
**File:** [`02-ssl-certificate-generation.md`](02-ssl-certificate-generation.md)

Secure your website with free SSL/TLS certificates.

**Topics Covered:**
- Certbot installation
- SSL certificate generation
- HTTPS configuration
- HTTP to HTTPS redirect
- SSL security best practices
- Certificate verification

**Time Required:** 10-15 minutes

---

### 4️⃣ SSL Certificate Renewal
**File:** [`03-ssl-certificate-renewal.md`](03-ssl-certificate-renewal.md)

Set up automatic certificate renewal to prevent expiry.

**Topics Covered:**
- Automatic renewal configuration
- Systemd timer setup
- Manual renewal procedures
- Renewal hooks
- Monitoring and notifications
- Troubleshooting renewal issues

**Time Required:** 10 minutes

---

### 5️⃣ Subdomain Configuration
**File:** [`04-subdomain-configuration.md`](04-subdomain-configuration.md)

Configure multiple subdomains for different applications.

**Topics Covered:**
- Subdomain DNS setup
- Multiple server blocks
- Subdomain SSL certificates
- Wildcard subdomains
- Reverse proxy configuration
- Application-specific setups

**Time Required:** 15-20 minutes per subdomain

---

## 🔄 Configuration Flow

Follow this sequence for successful deployment:

```
┌─────────────────────────────────────────────────────────────┐
│                         START                                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 0: DNS Configuration (00-dns-configuration.md)        │
│  • Allocate Elastic IP                                       │
│  • Configure DNS records (A, CNAME)                          │
│  • Verify DNS propagation                                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ DNS Propagated? │
                    └─────────────────┘
                         │         │
                      No │         │ Yes
                         │         │
                         ▼         ▼
                  ┌──────────┐    │
                  │ Wait     │    │
                  │ 5-60 min │────┘
                  └──────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 1: Nginx Installation (01-nginx-installation.md)      │
│  • Install Nginx                                             │
│  • Configure firewall                                        │
│  • Create server blocks                                      │
│  • Test HTTP access                                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 2: SSL Certificate (02-ssl-certificate-generation.md) │
│  • Install Certbot                                           │
│  • Generate SSL certificate                                  │
│  • Configure HTTPS                                           │
│  • Test HTTPS access                                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 3: Auto-Renewal (03-ssl-certificate-renewal.md)       │
│  • Configure systemd timer                                   │
│  • Test renewal process                                      │
│  • Setup notifications                                       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │ Need Subdomains?│
                    └─────────────────┘
                         │         │
                      Yes│         │ No
                         │         │
                         ▼         ▼
┌──────────────────────────────┐  │
│  Step 4: Subdomain Config    │  │
│  (04-subdomain-config.md)    │  │
│  • Add subdomain DNS         │  │
│  • Create server blocks      │  │
│  • Generate SSL certs        │  │
└──────────────────────────────┘  │
                         │         │
                         └────┬────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    DEPLOYMENT COMPLETE! ✅                   │
└─────────────────────────────────────────────────────────────┘
```

### Step-by-Step Checklist

- [ ] **Step 0:** Configure DNS records
  - [ ] Allocate Elastic IP
  - [ ] Add A records
  - [ ] Verify DNS propagation
- [ ] **Step 1:** Install Nginx
  - [ ] Update system packages
  - [ ] Install Nginx
  - [ ] Configure firewall
  - [ ] Test HTTP access
- [ ] **Step 2:** Generate SSL certificate
  - [ ] Install Certbot
  - [ ] Generate certificate
  - [ ] Configure HTTPS
  - [ ] Test HTTPS access
- [ ] **Step 3:** Setup auto-renewal
  - [ ] Verify systemd timer
  - [ ] Test renewal process
  - [ ] Configure notifications
- [ ] **Step 4:** Configure subdomains (optional)
  - [ ] Add subdomain DNS records
  - [ ] Create server blocks
  - [ ] Generate subdomain SSL certificates

---

## 🌐 DNS Providers Supported

This guide includes detailed instructions for all major DNS providers:

| Provider | Setup Time | Propagation Time | Difficulty | Guide Section |
|----------|------------|------------------|------------|---------------|
| **AWS Route 53** | 5 min | 1-5 min | Easy | Step 5 |
| **Cloudflare** | 5 min | 2-5 min | Easy | Step 6 |
| **GoDaddy** | 5 min | 10-60 min | Easy | Step 7 |
| **Namecheap** | 5 min | 30-60 min | Easy | Step 8 |
| **Google Domains** | 5 min | 10-30 min | Easy | General |
| **Custom DNS** | 10 min | Varies | Medium | General |

### DNS Record Types Explained

| Record Type | Purpose | Example |
|-------------|---------|---------|
| **A** | Points domain to IPv4 address | `example.com → 54.123.45.67` |
| **AAAA** | Points domain to IPv6 address | `example.com → 2001:0db8::1` |
| **CNAME** | Alias for another domain | `www → example.com` |
| **MX** | Mail server records | `mail.example.com` |
| **TXT** | Text records for verification | `"verification-code"` |

---

## 📁 Project Structure

```
devops-nginx/
│
├── 00-dns-configuration.md          # DNS setup guide
├── 01-nginx-installation.md         # Nginx installation
├── 02-ssl-certificate-generation.md # SSL certificate setup
├── 03-ssl-certificate-renewal.md    # Auto-renewal configuration
├── 04-subdomain-configuration.md    # Subdomain setup
└── README.md                         # This file
```

---

## 💡 Common Use Cases

### 1. Static Website Hosting

Perfect for:
- Portfolio websites
- Landing pages
- Documentation sites
- Company websites

**Configuration:** Basic Nginx + SSL

---

### 2. Multiple Subdomains

Ideal for:
- Blog: `blog.example.com`
- API: `api.example.com`
- Admin panel: `admin.example.com`
- Shop: `shop.example.com`

**Configuration:** Multiple server blocks + SSL per subdomain

---

### 3. Reverse Proxy Setup

Great for:
- Node.js applications
- Python Flask/Django apps
- Docker containers
- Microservices

**Configuration:** Nginx reverse proxy + SSL

---

### 4. Development & Staging

Useful for:
- Development: `dev.example.com`
- Staging: `staging.example.com`
- Testing: `test.example.com`

**Configuration:** Subdomain isolation + SSL

---

## 🔧 Troubleshooting

### Common Issues & Solutions

| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| **DNS not resolving** | DNS not propagated | Wait 5-60 minutes, check with `nslookup` |
| **502 Bad Gateway** | Nginx not running | `sudo systemctl restart nginx` |
| **SSL certificate error** | Certificate expired | `sudo certbot renew --force-renewal` |
| **Permission denied** | Wrong file permissions | `sudo chown -R www-data:www-data /var/www` |
| **Port 80/443 blocked** | Security group issue | Check AWS security group rules |

### Quick Diagnostic Commands

```bash
# Check Nginx status
sudo systemctl status nginx

# Test Nginx configuration
sudo nginx -t

# View error logs
sudo tail -f /var/log/nginx/error.log

# Check DNS resolution
nslookup your-domain.com

# Test SSL certificate
sudo certbot certificates

# Check open ports
sudo ss -tlnp | grep -E ':(80|443)'
```

---

## 🛡️ Best Practices

### Security

- ✅ Always use HTTPS (SSL/TLS)
- ✅ Keep Nginx and system packages updated
- ✅ Configure security headers
- ✅ Use strong SSL protocols (TLS 1.2+)
- ✅ Implement rate limiting
- ✅ Regular security audits

### Performance

- ⚡ Enable gzip compression
- ⚡ Configure browser caching
- ⚡ Use HTTP/2
- ⚡ Optimize static file serving
- ⚡ Implement CDN for static assets

### Maintenance

- 🔄 Regular backups of configurations
- 🔄 Monitor SSL certificate expiry
- 🔄 Review access logs regularly
- 🔄 Keep documentation updated
- 🔄 Test disaster recovery procedures

### Monitoring

```bash
# Monitor access logs
sudo tail -f /var/log/nginx/access.log

# Monitor error logs
sudo tail -f /var/log/nginx/error.log

# Check certificate expiry
sudo certbot certificates | grep "Expiry Date"

# Monitor system resources
htop
```

---

## 📊 Performance Benchmarks

Expected performance metrics:

| Metric | Value | Notes |
|--------|-------|-------|
| **Response Time** | < 100ms | Static content |
| **Throughput** | 1000+ req/s | t2.micro instance |
| **SSL Handshake** | < 50ms | With HTTP/2 |
| **Uptime** | 99.9%+ | With proper monitoring |

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. 🍴 Fork the repository
2. 🔧 Create a feature branch (`git checkout -b feature/improvement`)
3. 💾 Commit your changes (`git commit -am 'Add new feature'`)
4. 📤 Push to the branch (`git push origin feature/improvement`)
5. 🔀 Create a Pull Request

### Areas for Contribution

- Additional DNS provider guides
- Performance optimization tips
- Security enhancements
- Troubleshooting scenarios
- Translation to other languages

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Nginx](https://nginx.org/) - High-performance web server
- [Let's Encrypt](https://letsencrypt.org/) - Free SSL/TLS certificates
- [Certbot](https://certbot.eff.org/) - SSL certificate automation
- [AWS](https://aws.amazon.com/) - Cloud infrastructure

---

## 📞 Support

Need help? Here are your options:

- 📖 Read the detailed guides in this repository
- 🐛 [Open an issue](https://github.com/yourusername/devops-nginx/issues)
- 💬 Check existing issues for solutions
- 📧 Contact: your-email@example.com

---

## 🗺️ Roadmap

Future enhancements planned:

- [ ] Docker containerization guide
- [ ] Kubernetes deployment
- [ ] CI/CD pipeline integration
- [ ] Monitoring with Prometheus/Grafana
- [ ] Load balancing configuration
- [ ] Advanced caching strategies
- [ ] WAF (Web Application Firewall) setup

---

## 📈 Stats

![GitHub stars](https://img.shields.io/github/stars/yourusername/devops-nginx?style=social)
![GitHub forks](https://img.shields.io/github/forks/yourusername/devops-nginx?style=social)
![GitHub issues](https://img.shields.io/github/issues/yourusername/devops-nginx)
![GitHub last commit](https://img.shields.io/github/last-commit/yourusername/devops-nginx)

---

<div align="center">

**⭐ If this guide helped you, please consider giving it a star! ⭐**

Made with ❤️ for the DevOps community

[Back to Top](#-devops-nginx-configuration-guide)

</div>
