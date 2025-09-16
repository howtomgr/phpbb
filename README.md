# phpbb Installation Guide

phpbb is a free and open-source bulletin board system. phpBB provides free flat-forum bulletin board software

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 1 core minimum
  - RAM: 512MB minimum
  - Storage: 1GB for data
  - Network: HTTP/HTTPS access
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 80 (default phpbb port)
  - None
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install phpbb
sudo dnf install -y phpbb

# Enable and start service
sudo systemctl enable --now phpbb

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Verify installation
phpbb --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install phpbb
sudo apt install -y phpbb

# Enable and start service
sudo systemctl enable --now phpbb

# Configure firewall
sudo ufw allow 80

# Verify installation
phpbb --version
```

### Arch Linux

```bash
# Install phpbb
sudo pacman -S phpbb

# Enable and start service
sudo systemctl enable --now phpbb

# Verify installation
phpbb --version
```

### Alpine Linux

```bash
# Install phpbb
apk add --no-cache phpbb

# Enable and start service
rc-update add phpbb default
rc-service phpbb start

# Verify installation
phpbb --version
```

### openSUSE/SLES

```bash
# Install phpbb
sudo zypper install -y phpbb

# Enable and start service
sudo systemctl enable --now phpbb

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Verify installation
phpbb --version
```

### macOS

```bash
# Using Homebrew
brew install phpbb

# Start service
brew services start phpbb

# Verify installation
phpbb --version
```

### FreeBSD

```bash
# Using pkg
pkg install phpbb

# Enable in rc.conf
echo 'phpbb_enable="YES"' >> /etc/rc.conf

# Start service
service phpbb start

# Verify installation
phpbb --version
```

### Windows

```bash
# Using Chocolatey
choco install phpbb

# Or using Scoop
scoop install phpbb

# Verify installation
phpbb --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/phpbb

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
phpbb --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable phpbb

# Start service
sudo systemctl start phpbb

# Stop service
sudo systemctl stop phpbb

# Restart service
sudo systemctl restart phpbb

# Check status
sudo systemctl status phpbb

# View logs
sudo journalctl -u phpbb -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add phpbb default

# Start service
rc-service phpbb start

# Stop service
rc-service phpbb stop

# Restart service
rc-service phpbb restart

# Check status
rc-service phpbb status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'phpbb_enable="YES"' >> /etc/rc.conf

# Start service
service phpbb start

# Stop service
service phpbb stop

# Restart service
service phpbb restart

# Check status
service phpbb status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start phpbb
brew services stop phpbb
brew services restart phpbb

# Check status
brew services list | grep phpbb
```

### Windows Service Manager

```powershell
# Start service
net start phpbb

# Stop service
net stop phpbb

# Using PowerShell
Start-Service phpbb
Stop-Service phpbb
Restart-Service phpbb

# Check status
Get-Service phpbb
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream phpbb_backend {
    server 127.0.0.1:80;
}

server {
    listen 80;
    server_name phpbb.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name phpbb.example.com;

    ssl_certificate /etc/ssl/certs/phpbb.example.com.crt;
    ssl_certificate_key /etc/ssl/private/phpbb.example.com.key;

    location / {
        proxy_pass http://phpbb_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName phpbb.example.com
    Redirect permanent / https://phpbb.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName phpbb.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/phpbb.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/phpbb.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:80/
    ProxyPassReverse / http://127.0.0.1:80/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend phpbb_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/phpbb.pem
    redirect scheme https if !{ ssl_fc }
    default_backend phpbb_backend

backend phpbb_backend
    balance roundrobin
    server phpbb1 127.0.0.1:80 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R phpbb:phpbb /etc/phpbb
sudo chmod 750 /etc/phpbb

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status phpbb

# View logs
sudo journalctl -u phpbb -f

# Monitor resource usage
top -p $(pgrep phpbb)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/phpbb"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/phpbb-backup-$DATE.tar.gz" /etc/phpbb /var/lib/phpbb

echo "Backup completed: $BACKUP_DIR/phpbb-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop phpbb

# Restore from backup
tar -xzf /backup/phpbb/phpbb-backup-*.tar.gz -C /

# Start service
sudo systemctl start phpbb
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u phpbb -n 100
sudo tail -f /var/log/phpbb/phpbb.log

# Check configuration
phpbb --version

# Check permissions
ls -la /etc/phpbb
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 80

# Test connectivity
telnet localhost 80

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep phpbb)

# Check disk I/O
iotop -p $(pgrep phpbb)

# Check connections
ss -an | grep 80
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  phpbb:
    image: phpbb:latest
    ports:
      - "80:80"
    volumes:
      - ./config:/etc/phpbb
      - ./data:/var/lib/phpbb
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update phpbb

# Debian/Ubuntu
sudo apt update && sudo apt upgrade phpbb

# Arch Linux
sudo pacman -Syu phpbb

# Alpine Linux
apk update && apk upgrade phpbb

# openSUSE
sudo zypper update phpbb

# FreeBSD
pkg update && pkg upgrade phpbb

# Always backup before updates
tar -czf /backup/phpbb-pre-update-$(date +%Y%m%d).tar.gz /etc/phpbb

# Restart after updates
sudo systemctl restart phpbb
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/phpbb

# Clean old logs
find /var/log/phpbb -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/phpbb
```

## Additional Resources

- Official Documentation: https://docs.phpbb.org/
- GitHub Repository: https://github.com/phpbb/phpbb
- Community Forum: https://forum.phpbb.org/
- Best Practices Guide: https://docs.phpbb.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
