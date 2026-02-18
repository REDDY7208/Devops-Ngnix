# DNS Configuration for EC2 Instance

## Overview
This guide covers complete DNS configuration for your domain to point to your EC2 instance. Follow each step and test before proceeding to the next.

---

## Prerequisites

- Domain name purchased (from GoDaddy, Namecheap, Route53, etc.)
- EC2 instance running
- EC2 public IP address (Elastic IP recommended)

---

## Step 1: Get Your EC2 Public IP Address

### Via AWS Console:
1. Go to EC2 Console
2. Select your instance
3. Copy the "Public IPv4 address"

### Via SSH (if connected):
```bash
curl ifconfig.me
```

Or:
```bash
curl http://checkip.amazonaws.com
```

**Note your IP:** `XX.XX.XX.XX`

### ✅ Test Step 1:
Verify you have your EC2 public IP address.

---

## Step 2: Allocate Elastic IP (Recommended)

### Why Elastic IP?
- EC2 public IP changes when instance stops/starts
- Elastic IP remains permanent
- No DNS changes needed after instance restart

### Allocate Elastic IP:

1. Go to EC2 Console
2. Click "Elastic IPs" in left menu
3. Click "Allocate Elastic IP address"
4. Click "Allocate"
5. Select the new Elastic IP
6. Click "Actions" → "Associate Elastic IP address"
7. Select your instance
8. Click "Associate"

### Via AWS CLI:
```bash
aws ec2 allocate-address --domain vpc
aws ec2 associate-address --instance-id i-xxxxx --allocation-id eipalloc-xxxxx
```

**Note your Elastic IP:** `XX.XX.XX.XX`

### ✅ Test Step 2:
```bash
ping your-elastic-ip
```

Should receive responses.

---

## Step 3: Choose DNS Provider

Common DNS providers:
- **AWS Route 53** (recommended for AWS)
- **Cloudflare** (free, fast, with CDN)
- **GoDaddy** (if domain purchased there)
- **Namecheap** (if domain purchased there)
- **Google Domains**

This guide covers all major providers.

---

## Step 4: Configure DNS Records

### Understanding DNS Record Types:

| Record Type | Purpose | Example |
|-------------|---------|---------|
| A Record | Points domain to IPv4 address | example.com → 54.123.45.67 |
| AAAA Record | Points domain to IPv6 address | example.com → 2001:0db8::1 |
| CNAME Record | Points subdomain to another domain | www → example.com |
| MX Record | Mail server records | mail.example.com |
| TXT Record | Text records (verification, SPF) | Various text data |

---

## Step 5: AWS Route 53 Configuration

### Create Hosted Zone:

1. Go to Route 53 Console
2. Click "Hosted zones"
3. Click "Create hosted zone"
4. Enter your domain name: `example.com`
5. Type: Public hosted zone
6. Click "Create hosted zone"

### Add A Record:

1. Click "Create record"
2. Record name: Leave blank (for root domain)
3. Record type: A
4. Value: Your EC2 Elastic IP
5. TTL: 300 seconds
6. Click "Create records"

### Add WWW Record:

1. Click "Create record"
2. Record name: `www`
3. Record type: A
4. Value: Your EC2 Elastic IP
5. TTL: 300 seconds
6. Click "Create records"

### Update Nameservers:

Route 53 provides 4 nameservers:
```
ns-123.awsdns-12.com
ns-456.awsdns-45.net
ns-789.awsdns-78.org
ns-012.awsdns-01.co.uk
```

Copy these nameservers and update at your domain registrar.

### ✅ Test Step 5:
```bash
nslookup example.com ns-123.awsdns-12.com
```

Should return your EC2 IP.

---

## Step 6: Cloudflare Configuration

### Add Site to Cloudflare:

1. Go to Cloudflare Dashboard
2. Click "Add a Site"
3. Enter your domain: `example.com`
4. Select Free plan
5. Click "Add site"

### Add DNS Records:

1. Click "DNS" in left menu
2. Click "Add record"

**Root Domain (A Record):**
- Type: A
- Name: @
- IPv4 address: Your EC2 IP
- Proxy status: DNS only (gray cloud)
- TTL: Auto
- Click "Save"

**WWW Subdomain (A Record):**
- Type: A
- Name: www
- IPv4 address: Your EC2 IP
- Proxy status: DNS only (gray cloud)
- TTL: Auto
- Click "Save"

### Update Nameservers:

Cloudflare provides 2 nameservers:
```
alice.ns.cloudflare.com
bob.ns.cloudflare.com
```

Update these at your domain registrar.

### ✅ Test Step 6:
```bash
nslookup example.com alice.ns.cloudflare.com
```

Should return your EC2 IP.

---

## Step 7: GoDaddy Configuration

### Access DNS Management:

1. Go to GoDaddy.com
2. Sign in to your account
3. Click "My Products"
4. Find your domain
5. Click "DNS" button

### Add A Records:

**Root Domain:**
1. Click "Add" button
2. Type: A
3. Name: @
4. Value: Your EC2 IP
5. TTL: 600 seconds (or 1 hour)
6. Click "Save"

**WWW Subdomain:**
1. Click "Add" button
2. Type: A
3. Name: www
4. Value: Your EC2 IP
5. TTL: 600 seconds
6. Click "Save"

### Remove Default Records (if any):

Delete any existing A records for @ and www that point to GoDaddy parking page.

### ✅ Test Step 7:
Wait 10-15 minutes, then:
```bash
nslookup example.com
```

Should return your EC2 IP.

---

## Step 8: Namecheap Configuration

### Access DNS Management:

1. Go to Namecheap.com
2. Sign in to your account
3. Click "Domain List"
4. Click "Manage" next to your domain
5. Click "Advanced DNS" tab

### Add A Records:

**Root Domain:**
1. Click "Add New Record"
2. Type: A Record
3. Host: @
4. Value: Your EC2 IP
5. TTL: Automatic
6. Click "Save"

**WWW Subdomain:**
1. Click "Add New Record"
2. Type: A Record
3. Host: www
4. Value: Your EC2 IP
5. TTL: Automatic
6. Click "Save"

### Remove Default Records:

Delete any existing parking page records.

### ✅ Test Step 8:
Wait 10-15 minutes, then:
```bash
nslookup example.com
```

Should return your EC2 IP.

---

## Step 9: Verify DNS Propagation

DNS changes take time to propagate globally (5 minutes to 48 hours).

### Check DNS Propagation:

**Online Tools:**
- https://www.whatsmydns.net/
- https://dnschecker.org/
- https://www.dnswatch.info/

Enter your domain and check if it resolves to your EC2 IP worldwide.

### Command Line Check:

Check A record:
```bash
nslookup example.com
```

Check with specific DNS server:
```bash
nslookup example.com 8.8.8.8
```

Detailed DNS query:
```bash
dig example.com
```

Check WWW subdomain:
```bash
nslookup www.example.com
```

### ✅ Test Step 9:
All commands should return your EC2 IP address.

---

## Step 10: Test DNS Resolution

### Test from Multiple Locations:

**Google DNS (8.8.8.8):**
```bash
nslookup example.com 8.8.8.8
```

**Cloudflare DNS (1.1.1.1):**
```bash
nslookup example.com 1.1.1.1
```

**OpenDNS (208.67.222.222):**
```bash
nslookup example.com 208.67.222.222
```

All should return your EC2 IP.

### ✅ Test Step 10:
DNS resolves correctly from multiple DNS servers.

---

## Step 11: Test HTTP Access

### Test Root Domain:

```bash
curl http://example.com
```

Should return your website content or Nginx default page.

### Test WWW Subdomain:

```bash
curl http://www.example.com
```

Should return your website content.

### Test in Browser:

Open browser and visit:
- `http://example.com`
- `http://www.example.com`

Both should load your website.

### ✅ Test Step 11:
Website loads successfully via domain name.

---

## Step 12: Advanced DNS Configuration

### Add Subdomain (Optional):

**Example: blog.example.com**

Add A Record:
- Type: A
- Name: blog
- Value: Your EC2 IP
- TTL: 300

Or CNAME Record:
- Type: CNAME
- Name: blog
- Value: example.com
- TTL: 300

### Add Mail Records (Optional):

**MX Record:**
- Type: MX
- Name: @
- Value: mail.example.com
- Priority: 10
- TTL: 300

### Add TXT Record (Optional):

For domain verification:
- Type: TXT
- Name: @
- Value: "verification-code-here"
- TTL: 300

---

## Step 13: DNS Troubleshooting

### DNS Not Resolving:

Check nameservers:
```bash
dig NS example.com
```

Check if nameservers are updated at registrar.

### Wrong IP Returned:

Clear local DNS cache:

**Ubuntu:**
```bash
sudo systemd-resolve --flush-caches
```

**Windows:**
```cmd
ipconfig /flushdns
```

**Mac:**
```bash
sudo dscacheutil -flushcache
```

### Slow Propagation:

Reduce TTL before making changes:
1. Set TTL to 300 seconds (5 minutes)
2. Wait for old TTL to expire
3. Make DNS changes
4. Changes propagate faster

### Check DNS Records:

```bash
dig example.com ANY
```

Shows all DNS records for domain.

### Trace DNS Path:

```bash
dig +trace example.com
```

Shows DNS resolution path from root servers.

---

## Step 14: DNS Best Practices

### Use Elastic IP:
- Prevents IP changes
- No DNS updates needed after instance restart

### Set Appropriate TTL:
- Low TTL (300s): For frequent changes
- High TTL (3600s): For stable configurations

### Configure Both @ and WWW:
- Ensures domain works with and without www

### Enable DNSSEC (Optional):
- Adds security to DNS queries
- Prevents DNS spoofing

### Monitor DNS:
- Use monitoring tools
- Set up alerts for DNS failures

---

## Step 15: Verify Complete DNS Setup

### Final Verification Checklist:

✅ EC2 instance has Elastic IP
✅ DNS A record points to EC2 IP
✅ WWW subdomain configured
✅ DNS propagation complete
✅ Domain resolves from multiple DNS servers
✅ Website loads via domain name
✅ Both http://example.com and http://www.example.com work

### Test All Records:

```bash
# Test root domain
nslookup example.com

# Test www subdomain
nslookup www.example.com

# Test with dig
dig example.com

# Test HTTP access
curl -I http://example.com

# Check DNS propagation
curl "https://dns.google/resolve?name=example.com&type=A"
```

### ✅ Test Step 15:
All tests pass successfully.

---

## DNS Configuration Flow

```
1. Get EC2 IP → Test: Ping IP
2. Allocate Elastic IP → Test: Ping Elastic IP
3. Choose DNS Provider → No test needed
4. Add A Records → Test: nslookup with provider's nameserver
5. Update Nameservers at Registrar → Test: dig NS domain.com
6. Wait for Propagation → Test: nslookup from multiple DNS servers
7. Verify Resolution → Test: nslookup domain.com
8. Test HTTP Access → Test: curl http://domain.com
9. Verify in Browser → Test: Open domain in browser
```

---

## Common DNS Record Examples

### Basic Setup:
```
Type: A
Name: @
Value: 54.123.45.67
TTL: 300

Type: A
Name: www
Value: 54.123.45.67
TTL: 300
```

### With CNAME:
```
Type: A
Name: @
Value: 54.123.45.67
TTL: 300

Type: CNAME
Name: www
Value: example.com
TTL: 300
```

### Multiple Subdomains:
```
Type: A
Name: @
Value: 54.123.45.67

Type: A
Name: blog
Value: 54.123.45.67

Type: A
Name: api
Value: 54.123.45.67

Type: CNAME
Name: www
Value: example.com
```

---

## DNS Propagation Time

| Provider | Typical Time |
|----------|--------------|
| Route 53 | 1-5 minutes |
| Cloudflare | 2-5 minutes |
| GoDaddy | 10-60 minutes |
| Namecheap | 30-60 minutes |
| Others | Up to 48 hours |

---

## Next Steps

After DNS configuration is complete and tested, proceed to:
- **01-nginx-installation.md** - Install Nginx web server
- **02-ssl-certificate-generation.md** - Generate SSL certificate (requires working DNS)
- **03-ssl-certificate-renewal.md** - Set up certificate renewal

---

## Important Notes

- DNS changes can take up to 48 hours to propagate globally
- Always use Elastic IP for production servers
- Test DNS from multiple locations before proceeding
- Lower TTL before making DNS changes for faster updates
- Keep nameserver information documented

---

## DNS Configuration Complete!

Your domain is now configured and pointing to your EC2 instance. You can proceed with Nginx installation and SSL certificate generation.
