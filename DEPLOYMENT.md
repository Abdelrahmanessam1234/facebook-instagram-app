# Facebook/Instagram Messaging App - Deployment Documentation

## 📋 Overview

This is a Facebook/Instagram messaging integration web application deployed on a Hostinger VPS Ubuntu server with Nginx web server, SSL certificate, and Git-based deployment workflow.

---

## 🌐 Live Application

- **URL**: https://apps.aisuperheros.tech
- **Server IP**: 69.62.114.38
- **Port**: 8000 (Nginx)
- **SSL**: Let's Encrypt (via DNS challenge)

---

## 🏗️ Infrastructure Setup

### Server Details
- **Provider**: Hostinger
- **OS**: Ubuntu Linux
- **Web Server**: Nginx
- **Port Configuration**: 
  - Port 80: Docker (already occupied)
  - Port 8000: Nginx (custom port for this app)

### Domain Configuration
- **Domain**: apps.aisuperheros.tech
- **DNS**: Configured to point to 69.62.114.38
- **Subdomain**: Created specifically for this application

---

## 📦 Deployment Architecture

```
GitHub Repository (Source)
        ↓
    git pull
        ↓
Server: /var/www/apps.aisuperheros.tech (Deployed Files)
        ↓
    Nginx (Port 8000)
        ↓
    SSL Certificate (Let's Encrypt)
        ↓
    Public Access: https://apps.aisuperheros.tech
```

---

## 🚀 Initial Deployment Steps

### 1. Server Setup

#### SSH Access
```bash
ssh root@69.62.114.38
```

#### Install Required Software
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Nginx
sudo apt install nginx -y

# Install Git
sudo apt install git -y

# Install Certbot for SSL
sudo apt install certbot python3-certbot-nginx -y
```

### 2. Configure Nginx

#### Create Nginx Configuration
```bash
sudo nano /etc/nginx/sites-available/apps.aisuperheros.tech
```

#### Nginx Configuration Content
```nginx
server {
    listen 8000;
    listen [::]:8000;
    
    server_name apps.aisuperheros.tech;
    
    root /var/www/apps.aisuperheros.tech;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
    
    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
```

#### Enable the Site
```bash
# Create symbolic link
sudo ln -s /etc/nginx/sites-available/apps.aisuperheros.tech /etc/nginx/sites-enabled/

# Test Nginx configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

### 3. SSL Certificate Setup

**Note**: Port 80 was occupied by Docker, so DNS challenge method was used instead of HTTP challenge.

```bash
# Use DNS challenge method for SSL certificate
sudo certbot certonly --manual --preferred-challenges dns -d apps.aisuperheros.tech

# Follow prompts to add TXT record to DNS
# After DNS propagation, certificate is issued
```

#### Update Nginx for SSL
```bash
sudo nano /etc/nginx/sites-available/apps.aisuperheros.tech
```

Add SSL configuration:
```nginx
server {
    listen 8000 ssl http2;
    listen [::]:8000 ssl http2;
    
    server_name apps.aisuperheros.tech;
    
    ssl_certificate /etc/letsencrypt/live/apps.aisuperheros.tech/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/apps.aisuperheros.tech/privkey.pem;
    
    root /var/www/apps.aisuperheros.tech;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
# Restart Nginx
sudo systemctl restart nginx
```

### 4. Deploy Application Files

#### Create Project Directory
```bash
sudo mkdir -p /var/www/apps.aisuperheros.tech
cd /var/www/apps.aisuperheros.tech
```

#### Clone from GitHub
```bash
# Initialize Git repository
git init

# Add remote repository
git remote add origin https://github.com/Abdelrahmanessam1234/fb-instagram-demo.git

# Configure safe directory (if needed)
git config --global --add safe.directory /var/www/apps.aisuperheros.tech

# Pull the code
git pull origin main
```

#### Set Permissions
```bash
sudo chown -R www-data:www-data /var/www/apps.aisuperheros.tech
sudo chmod -R 755 /var/www/apps.aisuperheros.tech
```

---

## 🔄 Update/Deployment Workflow

### On Local Machine (Development)

1. **Make Changes**
   - Edit files locally in: `C:\Users\GX7124A\Desktop\facebook-app-final`

2. **Commit Changes**
   ```bash
   git add .
   git commit -m "Description of changes"
   ```

3. **Push to GitHub**
   ```bash
   git push origin main
   ```

### On Server (Production)

1. **SSH into Server**
   ```bash
   ssh root@69.62.114.38
   ```

2. **Navigate to Project Directory**
   ```bash
   cd /var/www/apps.aisuperheros.tech
   ```

3. **Pull Latest Changes**
   ```bash
   git pull origin main
   ```

4. **Verify Changes**
   ```bash
   ls -la
   ```

5. **Test the Application**
   - Open browser: https://apps.aisuperheros.tech

**Note**: No Nginx restart needed for HTML/CSS/JS changes. They're served directly.

---

## 🔧 Troubleshooting Past Issues

### Issue 1: Git Merge Conflicts
**Problem**: Merge conflicts when pulling on server

**Solution**:
```bash
# Reset to remote version
git reset --hard origin/main
```

### Issue 2: Safe Directory Warning
**Problem**: Git refused to work due to ownership

**Solution**:
```bash
git config --global --add safe.directory /var/www/apps.aisuperheros.tech
```

### Issue 3: Port 80 Occupied by Docker
**Problem**: Couldn't use standard HTTPS port 443 or HTTP port 80

**Solution**: 
- Used custom port 8000 for Nginx
- Configured SSL via DNS challenge instead of HTTP challenge

---

## 📁 Application File Structure

```
/var/www/apps.aisuperheros.tech/
├── index.html              # Login & Facebook integration
├── agent.html              # Webhook configuration page
├── messages.html           # Messaging interface (main app)
├── privacy.html            # Privacy policy
├── README.md               # Project documentation
└── .git/                   # Git repository data
```

---

## 🔐 Security Configuration

### SSL/TLS
- **Certificate Authority**: Let's Encrypt
- **Protocol**: TLS 1.2+
- **Renewal**: Manual (DNS challenge method)

### Nginx Security Headers
- X-Frame-Options: SAMEORIGIN
- X-Content-Type-Options: nosniff
- X-XSS-Protection: 1; mode=block

### File Permissions
- Owner: www-data (Nginx user)
- Permissions: 755 (readable/executable by all, writable by owner)

---

## 🔗 External Integrations

### Facebook/Instagram
- **Graph API Version**: v20.0
- **App ID**: Configured in index.html
- **Permissions**: 
  - pages_messaging
  - pages_manage_metadata
  - pages_show_list
  - pages_read_engagement
  - instagram_basic
  - instagram_manage_messages
  - business_management

### n8n Webhooks
- **Webhook Base URL**: https://n8n.srv902523.hstgr.cloud/webhook/
- **Endpoints**:
  - `get-mesg-fb` - Fetch Facebook messages
  - `get-mesg-ig` - Fetch Instagram messages
  - `save-send-text-fb` - Save sent Facebook messages
  - `save-send-text-ig` - Save sent Instagram messages
  - `respond-with-AI-hover` - AI response webhook

---

## 📊 Monitoring & Maintenance

### Check Nginx Status
```bash
sudo systemctl status nginx
```

### View Nginx Logs
```bash
# Access logs
sudo tail -f /var/log/nginx/access.log

# Error logs
sudo tail -f /var/log/nginx/error.log
```

### Check SSL Certificate Expiry
```bash
sudo certbot certificates
```

### Restart Nginx (if needed)
```bash
sudo systemctl restart nginx
```

---

## 🎯 Key Technical Decisions

1. **Port 8000**: Chosen because Docker occupied standard ports
2. **DNS Challenge**: Used for SSL because port 80 was unavailable
3. **Git Workflow**: Direct pull from GitHub instead of CI/CD pipeline
4. **Static Files**: No backend server needed - pure HTML/CSS/JS served by Nginx
5. **Client-Side Processing**: All Facebook API calls made from browser

---

## 📝 Version Control

### GitHub Repository
- **Owner**: Abdelrahmanessam1234
- **Repo**: fb-instagram-demo
- **Branch**: main
- **Latest Commit**: 12bd256 (AI hover response feature)

### Recent Updates
- Added AI hover response feature
- Removed toggle button for AI agent
- Enhanced message UI with platform-specific themes
- Added Instagram/Facebook profile headers

---

## 🚨 Important Notes

1. **App Secret**: Currently exposed in client-side code (index.html) - Should be moved to backend
2. **Token Storage**: Using localStorage - Consider security implications
3. **No Database**: Messages fetched from n8n webhooks on-demand
4. **Manual SSL Renewal**: Need to renew SSL certificate manually via DNS challenge
5. **No Backup Strategy**: Consider implementing automated backups

---

## 📞 Support & Resources

- **Server Provider**: Hostinger Support
- **SSL Certificate**: Let's Encrypt Documentation
- **Facebook API**: Meta for Developers Documentation
- **Nginx**: Official Nginx Documentation

---

## ✅ Deployment Checklist

When deploying updates:
- [ ] Test locally first
- [ ] Commit changes with clear message
- [ ] Push to GitHub
- [ ] SSH into server
- [ ] Navigate to project directory
- [ ] Pull latest changes
- [ ] Verify files updated
- [ ] Test live application
- [ ] Check browser console for errors
- [ ] Test Facebook/Instagram integration

---

*Last Updated: October 7, 2025*
*Deployment Version: Production on Port 8000*
