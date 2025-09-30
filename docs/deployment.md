# Marketing Automation Platform - Deployment Guide

## Production Deployment

This guide covers deploying Marketing Automation Platform to a production environment with enterprise-grade security, performance, and reliability.

## System Requirements

### Minimum Requirements
- **CPU**: 2 cores, 2.4GHz
- **RAM**: 4GB (8GB recommended)
- **Storage**: 50GB SSD (100GB recommended)
- **Network**: 100Mbps connection

### Recommended Production Requirements
- **CPU**: 4+ cores, 3.0GHz+
- **RAM**: 16GB+ (32GB for high-volume)
- **Storage**: 200GB+ SSD with RAID configuration
- **Network**: 1Gbps+ connection with load balancing

### Software Requirements
- **Operating System**: Ubuntu 20.04 LTS+ or CentOS 8+
- **Web Server**: Apache 2.4+ or Nginx 1.18+
- **Database**: MySQL 8.0+ or MariaDB 10.6+
- **PHP**: 8.1+ with required extensions
- **Composer**: Latest version
- **SSL Certificate**: Valid SSL certificate for HTTPS

## PHP Configuration

### Required PHP Extensions
```bash
php-mysql
php-gd
php-mbstring
php-xml
php-curl
php-zip
php-intl
php-openssl
php-imap
php-bcmath
php-json
php-fileinfo
php-tokenizer
php-xmlwriter
php-simplexml
php-dom
php-pdo
php-pdo_mysql
```

### PHP Configuration (php.ini)
```ini
memory_limit = 512M
max_execution_time = 300
upload_max_filesize = 100M
post_max_size = 100M
max_input_vars = 3000
date.timezone = UTC
```

## Database Setup

### MySQL Configuration
```sql
-- Create database and user
CREATE DATABASE marketing_automation CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'ma_user'@'localhost' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON marketing_automation.* TO 'ma_user'@'localhost';
FLUSH PRIVILEGES;
```

### Database Optimization
```ini
# MySQL my.cnf optimizations
innodb_buffer_pool_size = 1G
innodb_log_file_size = 256M
innodb_flush_log_at_trx_commit = 2
query_cache_size = 64M
max_connections = 200
```

## Web Server Configuration

### Apache Configuration
```apache
<VirtualHost *:443>
    ServerName your-domain.com
    DocumentRoot /var/www/marketing-automation
    
    SSLEngine on
    SSLCertificateFile /path/to/certificate.crt
    SSLCertificateKeyFile /path/to/private.key
    
    <Directory /var/www/marketing-automation>
        AllowOverride All
        Require all granted
    </Directory>
    
    # Security headers
    Header always set X-Content-Type-Options nosniff
    Header always set X-Frame-Options DENY
    Header always set X-XSS-Protection "1; mode=block"
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
</VirtualHost>
```

### Nginx Configuration
```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;
    root /var/www/marketing-automation;
    index index.php;
    
    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;
    
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    
    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }
    
    # Security headers
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options DENY;
    add_header X-XSS-Protection "1; mode=block";
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";
}
```

## Installation Process

### 1. Download and Extract
```bash
# Download platform package
wget https://your-domain.com/marketing-automation-latest.tar.gz
tar -xzf marketing-automation-latest.tar.gz
mv marketing-automation /var/www/
chown -R www-data:www-data /var/www/marketing-automation
```

### 2. Set Permissions
```bash
# Set proper permissions
chmod -R 755 /var/www/marketing-automation
chmod -R 777 /var/www/marketing-automation/var/cache
chmod -R 777 /var/www/marketing-automation/var/logs
chmod -R 777 /var/www/marketing-automation/media
```

### 3. Install Dependencies
```bash
cd /var/www/marketing-automation
composer install --no-dev --optimize-autoloader
```

### 4. Configure Environment
```bash
# Copy environment configuration
cp .env.dist .env.local

# Edit configuration file
nano .env.local
```

### 5. Database Migration
```bash
# Run database migrations
php bin/console doctrine:migrations:migrate --no-interaction
```

### 6. Web Installer
Navigate to `https://your-domain.com` and complete the web-based installation wizard.

## Cron Job Configuration

### Required Cron Jobs
```bash
# Add to crontab
* * * * * cd /var/www/marketing-automation && php bin/console marketing:segments:update
* * * * * cd /var/www/marketing-automation && php bin/console marketing:campaigns:update
* * * * * cd /var/www/marketing-automation && php bin/console marketing:campaigns:trigger
* * * * * cd /var/www/marketing-automation && php bin/console marketing:emails:send
* * * * * cd /var/www/marketing-automation && php bin/console marketing:webhooks:process
```

## Security Configuration

### File Permissions
```bash
# Secure file permissions
find /var/www/marketing-automation -type f -exec chmod 644 {} \;
find /var/www/marketing-automation -type d -exec chmod 755 {} \;
chmod 600 /var/www/marketing-automation/.env.local
```

### Firewall Configuration
```bash
# UFW firewall rules
ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
```

### SSL/TLS Configuration
- Use Let's Encrypt or commercial SSL certificates
- Enable HTTP/2 for improved performance
- Configure HSTS headers for enhanced security

## Performance Optimization

### Caching Configuration
```bash
# Enable Redis caching (recommended)
# Install Redis server
apt-get install redis-server

# Configure Redis in .env.local
REDIS_URL=redis://localhost:6379
```

### CDN Configuration
- Configure CDN for static assets
- Enable gzip compression
- Optimize images and assets

### Database Optimization
- Regular database maintenance
- Index optimization
- Query performance monitoring

## Monitoring and Maintenance

### Log Monitoring
```bash
# Monitor application logs
tail -f /var/www/marketing-automation/var/logs/prod.log

# Monitor web server logs
tail -f /var/log/apache2/access.log
tail -f /var/log/apache2/error.log
```

### Backup Strategy
```bash
# Database backup script
#!/bin/bash
mysqldump -u ma_user -p marketing_automation > backup_$(date +%Y%m%d_%H%M%S).sql

# File backup script
tar -czf files_backup_$(date +%Y%m%d_%H%M%S).tar.gz /var/www/marketing-automation/media
```

### Health Checks
- Monitor server resources (CPU, RAM, disk)
- Database connection monitoring
- Application response time tracking
- SSL certificate expiration monitoring

## Troubleshooting

### Common Issues
1. **Permission Errors**: Ensure proper file permissions
2. **Database Connection**: Verify database credentials and connectivity
3. **Memory Issues**: Increase PHP memory limit
4. **SSL Errors**: Check certificate configuration

### Support
For technical support and assistance with deployment, contact our professional services team.

---

*Marketing Automation Platform - Professional Marketing Automation Solutions*
