# Konfigurasi Backend FirtualHost Reverse Proxy Wordpress
Berikut adalah Konfigurasi apache
```
nano /etc/apache2/sites-available/8081-web-pudin.eu.org.conf
```
Berikut Kode nya :
```
<VirtualHost *:8081>
    ServerAdmin hi.pudin@gmail.com
    DocumentRoot /var/www/public_html/web-pudin

    # ==========================================
    # DOCUMENT ROOT
    # ==========================================
    <Directory /var/www/public_html/web-pudin>
        Options -Indexes +FollowSymLinks -MultiViews
        AllowOverride All
        Require all granted
    </Directory>


    # ==========================================
    # PROTECT SENSITIVE WORDPRESS FILES
    # ==========================================
    <Directory /var/www/public_html/web-pudin>
        <FilesMatch "^(wp-config\.php|xmlrpc\.php)$">
            Require all denied
        </FilesMatch>
        # Block sensitive backup and configuration files
        <FilesMatch "\.(bak|old|orig|save|swp|sql|ini|log)$">
            Require all denied
        </FilesMatch>
    </Directory>


    # ==========================================
    # DISABLE PHP EXECUTION IN WP-CONTENT
    # ==========================================
    <Directory /var/www/public_html/web-pudin/wp-content/uploads>
        Options -Indexes -ExecCGI
        AllowOverride None

        <FilesMatch "\.php$">
            Require all denied
        </FilesMatch>
    </Directory>


    # ==========================================
    # HTTP METHOD RESTRICTION
    # ==========================================
    <Directory /var/www/public_html/web-pudin>
        <LimitExcept GET POST HEAD>
            Require all denied
        </LimitExcept>
    </Directory>


    # ==========================================
    # GZIP COMPRESSION
    # ==========================================
    <IfModule mod_deflate.c>
        AddOutputFilterByType DEFLATE text/html
        AddOutputFilterByType DEFLATE text/plain
        AddOutputFilterByType DEFLATE text/css
        AddOutputFilterByType DEFLATE text/xml
        AddOutputFilterByType DEFLATE text/javascript
        AddOutputFilterByType DEFLATE application/javascript
        AddOutputFilterByType DEFLATE application/json
        AddOutputFilterByType DEFLATE application/xml
        AddOutputFilterByType DEFLATE application/xhtml+xml
        AddOutputFilterByType DEFLATE application/rss+xml
        AddOutputFilterByType DEFLATE image/svg+xml
    </IfModule>

    # ==========================================
    # LOGGING
    # ==========================================
    ErrorLog ${APACHE_LOG_DIR}/8081-web-pudin-error.log
    CustomLog ${APACHE_LOG_DIR}/8081-web-pudin-access.log combined

</VirtualHost>

```
Pastikan juga kalau port 8081 sudah dibuka di apache
```
nano /etc/apache2/ports.conf
```
Masukan
```
Listen 8081
```
Perintah ini memeriksa sintaks file konfigurasi Apache dan melaporkan apakah ada kesalahan sebelum Anda memuat ulang server.
```
sudo apache2ctl configtest
```
Hasil yang diharapkan adalah
```
Syntax OK
```
Reload Apache
```
systemctl reload apache2
```
Restart Apache
```
systemctl restart apache2
```
Pastikan juga pada firewall sudah dibuka, jika menggunakan firewall.

### Pudin Saepudin
