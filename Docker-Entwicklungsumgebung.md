# Docker-Entwicklungsumgebung

Lokale WordPress + Divi 5 Entwicklungsumgebung mit Docker. Schneller Neustart, sauber getrennte Projekte, kein XAMPP-Chaos.

## Voraussetzungen

- Docker Desktop für Mac/Windows oder Docker + Docker Compose unter Linux
- WP-CLI (optional, aber empfohlen)
- VSCode oder ähnlicher Editor

## Projektstruktur

```
meinprojekt/
├── docker-compose.yml
├── .env                      ← Zugangsdaten (NICHT in Git!)
├── .env.example              ← Template für Teammitglieder
├── .gitignore
├── wp-content/
│   ├── plugins/              ← Eigene Plugins
│   ├── themes/               ← Child-Theme
│   └── uploads/              ← Medien (NICHT in Git!)
└── backups/                  ← DB-Dumps (NICHT in Git!)
```

## .env

```dotenv
DB_NAME=wordpress
DB_USER=wordpress
DB_PASSWORD=wordpress_passwort
DB_ROOT_PASSWORD=root_passwort
WP_TABLE_PREFIX=wp_
WP_DEBUG=true
SITE_URL=http://localhost:8080
SITE_TITLE=Mein Projekt
ADMIN_USER=admin
ADMIN_EMAIL=admin@beispiel.de
ADMIN_PASSWORD=sicheres_passwort
```

## docker-compose.yml

```yaml
version: "3.9"

services:

  db:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_DATABASE:      ${DB_NAME}
      MYSQL_USER:          ${DB_USER}
      MYSQL_PASSWORD:      ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
      - ./backups:/backups
    ports:
      - "3306:3306"

  wordpress:
    image: wordpress:php8.3-apache
    restart: unless-stopped
    depends_on:
      - db
    environment:
      WORDPRESS_DB_HOST:     db:3306
      WORDPRESS_DB_NAME:     ${DB_NAME}
      WORDPRESS_DB_USER:     ${DB_USER}
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD}
      WORDPRESS_TABLE_PREFIX: ${WP_TABLE_PREFIX}
      WORDPRESS_DEBUG:       ${WP_DEBUG}
    volumes:
      - wp_data:/var/www/html
      - ./wp-content/themes:/var/www/html/wp-content/themes
      - ./wp-content/plugins:/var/www/html/wp-content/plugins
      - ./wp-content/uploads:/var/www/html/wp-content/uploads
    ports:
      - "8080:80"

  phpmyadmin:
    image: phpmyadmin:latest
    restart: unless-stopped
    depends_on:
      - db
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
    ports:
      - "8081:80"

volumes:
  db_data:
  wp_data:
```

## Erste Inbetriebnahme

```bash
# Container starten
docker compose up -d

# WordPress-Installation abwarten (~15 Sekunden)
# Dann im Browser: http://localhost:8080/wp-admin/install.php
```

## WP-CLI — WordPress per Terminal steuern

```bash
# WP-CLI Alias (einmalig in ~/.zshrc oder ~/.bashrc eintragen)
alias wp="docker compose exec wordpress wp --allow-root"

# WordPress installieren (nach dem ersten Start)
wp core install \
  --url="http://localhost:8080" \
  --title="Mein Projekt" \
  --admin_user="admin" \
  --admin_email="admin@beispiel.de" \
  --admin_password="sicheres_passwort"

# Plugin installieren + aktivieren
wp plugin install advanced-custom-fields --activate

# Plugin aus zip installieren (z.B. Divi)
wp plugin install /var/www/html/Divi.zip --activate

# Child-Theme aktivieren
wp theme activate mein-child-theme

# Datenbank-Dump erstellen
wp db export /backups/backup-$(date +%Y%m%d).sql

# Datenbank-Dump einspielen
wp db import /backups/backup-20260101.sql

# URL ersetzen (z.B. nach Import von Produktionsdaten)
wp search-replace "https://kunde.de" "http://localhost:8080"

# Cache leeren
wp cache flush

# Plugins auflisten
wp plugin list
```

## Divi 5 installieren

Divi ist ein kostenpflichtiges Theme — die ZIP-Datei aus dem Elegant Themes Member-Bereich herunterladen:

```bash
# ZIP in den WordPress-Ordner kopieren
cp ~/Downloads/Divi.zip ./wp-content/

# Über WP-CLI installieren
wp theme install /var/www/html/wp-content/Divi.zip --activate
```

Oder im Browser: **Design → Themes → Neu hinzufügen → Hochladen**

## Nützliche Befehle

```bash
# Logs ansehen (live)
docker compose logs -f wordpress

# In den WordPress-Container wechseln
docker compose exec wordpress bash

# PHP-Version prüfen
docker compose exec wordpress php -v

# Container neustarten
docker compose restart wordpress

# Alle Container stoppen
docker compose down

# Alles löschen (VORSICHT: Datenbank wird geleert!)
docker compose down -v
```

## PHPMyAdmin

Nach dem Start erreichbar unter: **http://localhost:8081**

- Server: `db`
- Benutzer: aus `.env` (`DB_USER`)
- Passwort: aus `.env` (`DB_PASSWORD`)

## Tipps für die Entwicklung

**Warum `/var/www/html/wp-content/themes` als Volume?**
Der Ordner wird direkt in den Container gespiegelt — Änderungen an Theme-Dateien sind sofort aktiv, kein Container-Neustart nötig.

**Cache-Probleme?**
```bash
wp cache flush
wp rewrite flush
```

**wp-config.php anpassen:**
```bash
# Debug-Modus prüfen
wp config get WP_DEBUG
# Debug-Modus setzen
wp config set WP_DEBUG true --raw
wp config set WP_DEBUG_LOG true --raw
```

**SSL lokal (optional):**
Für lokale HTTPS-Unterstützung `mkcert` oder `Traefik` verwenden — für die meiste Entwicklungsarbeit ist HTTP (`http://localhost:8080`) ausreichend.
