# Apache HTTPS + PHP + SFTP Setup (offizielles httpd Docker Image)

> Alle Befehle direkt in der Container-Konsole eingeben.  
> Basis-Image: `httpd` (Apache/2.4.x, Unix) – Konfiguration liegt unter `/usr/local/apache2/`

---

## 1. Paketliste aktualisieren & Tools installieren

```bash
apt-get update
apt-get install -y openssl openssh-server
```

---

## 2. PHP installieren

```bash
apt-get install -y php libapache2-mod-php php-mysql
```

> Da das httpd-Image kein `a2enmod` kennt, wird das PHP-Modul manuell eingebunden (siehe Schritt 5).  
> `php-mysql` installiert den PDO MySQL-Treiber für Datenbankverbindungen.

---

## 2a. PHP-Extensions für Symfony installieren

```bash
apt-get install -y php-xml php-mbstring php-intl php-curl php-zip php-ctype php-iconv php-dom
```

---

## 2b. Composer installieren (PHP Paketmanager)

```bash
apt-get install -y php-cli
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
mv composer.phar /usr/local/bin/composer
rm composer-setup.php
```

---

## 2c. Node.js und npm installieren (für Angular / React)

```bash
apt-get install -y nodejs npm
```

---

## 3. SSL-Zertifikat erstellen

```bash
mkdir -p /usr/local/apache2/ssl

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /usr/local/apache2/ssl/server.key \
  -out /usr/local/apache2/ssl/server.crt \
  -subj "/C=DE/ST=State/L=City/O=MyOrg/CN=localhost"
```

---

## 4. httpd.conf anpassen – SSL & PHP aktivieren

```bash
cat > /usr/local/apache2/conf/httpd.conf << 'EOF'
ServerRoot "/usr/local/apache2"
ServerName localhost

Listen 80
Listen 443

LoadModule mpm_prefork_module modules/mod_mpm_prefork.so
LoadModule authn_file_module modules/mod_authn_file.so
LoadModule authn_core_module modules/mod_authn_core.so
LoadModule authz_host_module modules/mod_authz_host.so
LoadModule authz_groupfile_module modules/mod_authz_groupfile.so
LoadModule authz_user_module modules/mod_authz_user.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule access_compat_module modules/mod_access_compat.so
LoadModule auth_basic_module modules/mod_auth_basic.so
LoadModule reqtimeout_module modules/mod_reqtimeout.so
LoadModule filter_module modules/mod_filter.so
LoadModule mime_module modules/mod_mime.so
LoadModule log_config_module modules/mod_log_config.so
LoadModule env_module modules/mod_env.so
LoadModule headers_module modules/mod_headers.so
LoadModule setenvif_module modules/mod_setenvif.so
LoadModule version_module modules/mod_version.so
LoadModule ssl_module modules/mod_ssl.so
LoadModule rewrite_module modules/mod_rewrite.so
LoadModule unixd_module modules/mod_unixd.so
LoadModule status_module modules/mod_status.so
LoadModule autoindex_module modules/mod_autoindex.so
LoadModule dir_module modules/mod_dir.so
LoadModule alias_module modules/mod_alias.so
LoadModule php_module         /usr/lib/apache2/modules/libphp8.4.so

<IfModule unixd_module>
    User www-data
    Group www-data
</IfModule>

ServerAdmin you@example.com
DocumentRoot "/var/www/html"

<Directory "/var/www/html">
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>

DirectoryIndex index.php index.html

AddHandler php-script .php

<IfModule log_config_module>
    LogFormat "%h %l %u %t \"%r\" %>s %b" common
    CustomLog /proc/self/fd/1 common
</IfModule>

ErrorLog /proc/self/fd/2
LogLevel warn

<IfModule mime_module>
    TypesConfig conf/mime.types
    AddType application/x-compress .Z
    AddType application/x-gzip .gz .tgz
</IfModule>

# HTTP -> HTTPS Weiterleitung
<VirtualHost *:80>
    RewriteEngine On
    RewriteCond %{HTTPS} off
    RewriteRule ^ https://%{HTTP_HOST}:1000%{REQUEST_URI} [L,R=301]
</VirtualHost>

# HTTPS VirtualHost
<VirtualHost *:443>
    DocumentRoot "/var/www/html"
    ServerName localhost

    SSLEngine on
    SSLCertificateFile    /usr/local/apache2/ssl/server.crt
    SSLCertificateKeyFile /usr/local/apache2/ssl/server.key

    <Directory "/var/www/html">
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>

EOF
```

---

## 5. Apache neu starten

```bash
apachectl restart
```

---

## 6. PHP testen

```bash
echo '<?php phpinfo(); ?>' > /var/www/html/info.php
```

Dann im Browser aufrufen: `https://192.168.0.200:1000/info.php`

---

## 7. SFTP-Benutzer anlegen

```bash
# Benutzer ohne Login-Shell anlegen, Home direkt auf /var/www/html
useradd -m -d /var/www/html -s /usr/sbin/nologin sftpuser

# Passwort interaktiv setzen (wird zur Eingabe aufgefordert)
passwd sftpuser

# Root-aehnliche Rechte auf das gesamte Dateisystem
usermod -aG root sftpuser
chown -R sftpuser:sftpuser /var/www/html
chmod -R 755 /var/www/html

# Symlink upload entfernen falls vorhanden
rm -f /var/www/html/uploads
```

---

## 8. SFTP in sshd_config konfigurieren

```bash
# PasswordAuthentication aktivieren
sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config

# SFTP-Konfiguration fuer sftpuser anhaengen
cat >> /etc/ssh/sshd_config << 'EOF'

Match User sftpuser
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
EOF
```

---

## 9. SSH-Daemon starten

```bash
mkdir -p /var/run/sshd
/usr/sbin/sshd
```

Falls sshd bereits laeuft, Konfiguration neu laden:

```bash
kill -HUP $(pgrep sshd | head -1)
```

---

## Zusammenfassung

| Dienst              | Port (Host) | Port (Container) |
|---------------------|-------------|------------------|
| HTTPS               | 1000        | 443              |
| HTTP (→ HTTPS)      | —           | 80               |
| SFTP                | 1002        | 22               |

---

## Hinweise

- **Zertifikatswarnung:** Das selbstsignierte Zertifikat erzeugt eine Browser-Warnung – einfach akzeptieren. Fuer Produktion `certbot` verwenden.
- **SFTP verbinden:** `sftp sftpuser@192.168.0.200` – man landet direkt in `/var/www/html`.
- **Docker Ports:** Container muss mit `-p 1000:443 -p 1002:22 -p 80:80` gestartet sein.
