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

        <Directory /var/www/public_html/web-pudin/>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride All
                Order allow,deny
                allow from all
        </Directory>

        ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
        <Directory "/usr/lib/cgi-bin">
                AllowOverride None
                Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
                Order allow,deny
                Allow from all
        </Directory>

       # Secrule Engine dinonaktifkan untuk folder wp-admin
        <Directory /var/www/public_html/web-pudin/wp-admin>
            <IfModule mod_security2.c>
               SecRuleEngine Off
            </IfModule>
        </Directory>

        #Nonaktifkan Eksekusi PHP di Folder ini
        <Directory /var/www/public_html/web-pudin/wp-content>
                Options -ExecCGI
                AllowOverride None
                Options -Indexes
                Options All -Indexes
                <FilesMatch "\.(jpe?g|png|gif|pdf|mp3|mp4)$">
                        Order allow,deny
                        Allow from all
                </FilesMatch>
                <FilesMatch "\.php$">
                        Deny from all
                </FilesMatch>
        </Directory>
        # Lindungi file wp-config.php
        <Files wp-config.php>
                Order allow,deny
                Deny from all
        </Files>

        # Lindungi file xmlrpc.php
        <Files xmlrpc.php>
                Order allow,deny
                Deny from all
        </Files>

        # Batasi metode HTTP ke GET, POST, dan HEAD saja
        <Directory /var/www/public_html/web-pudin>
                <LimitExcept GET POST HEAD>
                        Deny from all
                </LimitExcept>
        </Directory>

        #COMPRES GZIP
        <IfModule mod_gzip.c>
                mod_gzip_on Yes
                mod_gzip_dechunk Yes
                mod_gzip_item_include file \.(html?|txt|css|js|php|pl)$
                mod_gzip_item_include handler ^cgi-script$
                mod_gzip_item_include mime ^text/.*
                mod_gzip_item_include mime ^application/x-javascript.*
                mod_gzip_item_exclude mime ^image/.*
                mod_gzip_item_exclude rspheader ^Content-Encoding:.*gzip.*
        </IfModule>

        # BEGIN DEFLATE COMPRESSION
        <IfModule mod_deflate.c>
                AddOutputFilterByType DEFLATE text/html
                AddOutputFilterByType DEFLATE text/css
                AddOutputFilterByType DEFLATE text/javascript
                AddOutputFilterByType DEFLATE text/xml
                AddOutputFilterByType DEFLATE text/plain
                AddOutputFilterByType DEFLATE image/x-icon
                AddOutputFilterByType DEFLATE image/svg+xml
                AddOutputFilterByType DEFLATE application/rss+xml
                AddOutputFilterByType DEFLATE application/javascript
                AddOutputFilterByType DEFLATE application/x-javascript
                AddOutputFilterByType DEFLATE application/xml
                AddOutputFilterByType DEFLATE application/xhtml+xml
                AddOutputFilterByType DEFLATE application/x-font
                AddOutputFilterByType DEFLATE application/x-font-truetype
                AddOutputFilterByType DEFLATE application/x-font-ttf
                AddOutputFilterByType DEFLATE application/x-font-otf
                AddOutputFilterByType DEFLATE application/x-font-opentype
                AddOutputFilterByType DEFLATE application/vnd.ms-fontobject
                AddOutputFilterByType DEFLATE font/ttf
                AddOutputFilterByType DEFLATE font/otf
                AddOutputFilterByType DEFLATE font/opentype
                # For Olders Browsers Which Can't Handle Compression
                BrowserMatch ^Mozilla/4 gzip-only-text/html
                BrowserMatch ^Mozilla/4\.0[678] no-gzip
                BrowserMatch \bMSIE !no-gzip !gzip-only-text/html
        </IfModule>

        # LOG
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
