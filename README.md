# PterodactylEggs

Docker-Images für die Pterodactyl-Eggs von EgoPvP Hosting. Die importierbare Egg-Datei des Webservers liegt unter
[`eggs/egg-egopvp-webserver.json`](eggs/egg-egopvp-webserver.json) und hängt an jedem
[Release](https://github.com/NoobKeksTV/PterodactylEggs/releases/latest) (Admin → Nests → Import Egg bzw. im Egg
„Update Egg“ mit der neuen Datei).

## Images

| Image | Egg | Inhalt |
|---|---|---|
| `ghcr.io/noobkekstv/egopvp-web:php8.4` | Webserver (NGINX + PHP) | Debian bookworm-slim, nginx stable von nginx.org (mind. 1.30.9), PHP-FPM 8.4 (sury), Composer, Git |
| `ghcr.io/noobkekstv/egopvp-web:php8.3` | Webserver (NGINX + PHP) | wie oben mit PHP 8.3 |
| `ghcr.io/noobkekstv/egopvp-web:php8.2` | Webserver (NGINX + PHP) | wie oben mit PHP 8.2 |
| `ghcr.io/noobkekstv/egopvp-web:static` | Webserver (NGINX + PHP) | nur nginx, ohne PHP |

PHP-Erweiterungen: opcache, mysql, pgsql, sqlite3, curl, gd, intl, mbstring, xml, zip, bcmath, redis, imagick.

## Baukasten (gemietet) – `eggs/egg-baukasten.json`

Egg für Baukasten als **gemietete** Software: Der Code steckt fest im Image `ghcr.io/noobkekstv/baukasten-pterodactyl`
(unter `/app`) und ist NICHT im Dateibrowser/SFTP sichtbar. Im Volume `/home/container` liegen nur Kundendaten
(`.env`, `storage`, SQLite-DB, `themes`). Gebaut wird das Image im Repo `WebsiteBuilder` (Workflow „Pterodactyl-Image“).

Das Paket ist **privat**. Damit Wings das Image ziehen kann, die GHCR-Zugangsdaten auf **jeder Node** in
`/etc/pterodactyl/config.yml` eintragen (Wings zieht Images über die Docker-API mit diesen Daten, nicht über `docker login`):

```yaml
docker:
  registries:
    ghcr.io:
      username: "NoobKeksTV"
      password: "<TOKEN_MIT_read:packages>"
```

Danach Wings neu starten: `systemctl restart wings`. Das Token erzeugst du unter GitHub → Settings → Developer
settings → Personal access tokens (classic) mit dem Scope `read:packages`.

**Einstellungen:** Das Egg enthält nur technische Variablen (Adresse, Datenbank, Upload-Größe, Proxy, Lizenz).
Name der Website, Admin-Konto, Module und Theme legt der Kunde im Einrichtungs-Assistenten fest und ändert sie später im
Admin. Die früheren Variablen `BK_SITE_NAME`, `BK_ADMIN_*`, `BK_MODULES` und `BK_THEME` sind ab 0.5.0 entfernt.

**Lizenz:** Die Variablen `BK_LICENSE_KEY` und `BK_LICENSE_SERVER` sind für Kunden unsichtbar. Den Key setzt das
EgoPvP Hosting Panel nach der Einrichtung automatisch, wenn im Paket der Schalter „Baukasten gehostet“ an ist.
Bestehende Server bekommen die neuen Variablen erst nach dem Egg-Update; danach im Panel unter
Admin › Baukasten-Lizenzen „Key erneut an Server senden“.

**Stoppen:** Stopp-Signal ist `^SIGTERM` (ab 0.4.1). Das `^` sagt Pterodactyl, dass es ein Signal ist – ohne `^`
wird der Wert nur als Text in die Konsole geschickt. Wer das Egg vor 0.4.1 importiert hat: Egg neu importieren oder im
Panel unter Nests › Baukasten › Configuration „Stop Command“ auf `^SIGTERM` setzen. Das Image (Core ≥ 1.2.1) versteht
zusätzlich den Konsolenbefehl `stop`.

Egg importieren/aktualisieren: [egg-baukasten.json](https://github.com/NoobKeksTV/PterodactylEggs/releases/latest/download/egg-baukasten.json).
Grenzen & Details: `deploy/pterodactyl/rental-image.md` im WebsiteBuilder-Repo.

## Webserver-Image (`images/web`)

Der Container erzeugt die nginx- und PHP-Konfiguration bei jedem Start aus `templates/` und liest dafür die
Egg-Variablen aus der Umgebung. Im Serverordner (`/home/container`) liegen nur Kundendateien:

| Pfad | Inhalt |
|---|---|
| `webroot/` | Website; ausgeliefert wird `webroot/` oder der Unterordner aus `DOC_ROOT` |
| `config/nginx/*.conf` | zusätzliche Anweisungen im `server`-Block |
| `config/php/*.ini` | zusätzliche PHP-Einstellungen |
| `logs/` | `access.log`, `php-error.log`, ab 50 MB rotiert |

### Hooks aus dem Repository (ab 0.2.0)

Damit Anwendungen wie Laravel ohne Handarbeit laufen, führt der Container Dateien aus dem eigenen Repository aus:

| Datei in `webroot/` | Variable zum Überschreiben | Wann |
|---|---|---|
| `.egopvp/install.sh` | `INSTALL_SCRIPT` (Pfad relativ zu `webroot/`) | nur einmal (ab 0.4.0): beim ersten Start oder `deploy`, bei dem die Datei vorhanden ist, vor dem Setup – z. B. `.env` anlegen, `key:generate`, Erstinstallation |
| `.egopvp/setup.sh` | `SETUP_SCRIPT` (Pfad relativ zu `webroot/`) | bei jedem Start vor nginx/PHP und nach jedem `deploy` – z. B. Composer im Unterordner, Migrationen |
| `.egopvp/cron.sh` | `CRON_COMMAND` (beliebiger Befehl) | jede Minute zur vollen Minute, Ausgabe in `logs/cron.log`, höchstens 10 Minuten pro Lauf |

Nach erfolgreichem Install-Skript legt der Container `/home/container/.egopvp-install-done` an (Zeitpunkt und Skript)
und überspringt es danach, auch bei jedem weiteren `deploy`. Schlägt es fehl, entsteht keine Marke und es läuft beim
nächsten Start erneut. Zum Wiederholen die Datei löschen und neu starten.

Alle Hooks laufen als Benutzer `container` mit `webroot/` als Arbeitsordner und allen Egg-Variablen. Gibt es die Dateien
nicht und sind die Variablen leer, passiert nichts. Schlägt ein Skript fehl, startet der Webserver trotzdem.
`.egopvp/` liegt nie im Document Root bzw. wird von nginx gesperrt (Punkt-Ordner).

Befehle über die Konsole (stdin): `reload` (neu erzeugen, mit `nginx -t` prüfen, ohne Neustart übernehmen),
`deploy` (Git nach `webroot/`, `composer install`, Hooks, `reload`), `status`, `stop`. Startmeldung:
`Webserver running on port <port>`.

Umgebungsvariablen: `SERVER_PORT`, `SERVER_MEMORY` (setzt Wings), `GIT_REPO`, `GIT_BRANCH`, `GIT_USERNAME`,
`GIT_TOKEN`, `DEPLOY_ON_START`, `INSTALL_SCRIPT`, `SETUP_SCRIPT`, `CRON_COMMAND`, `COMPOSER_INSTALL`, `DOC_ROOT`, `PHP_MEMORY_LIMIT`, `PHP_MAX_EXECUTION`,
`UPLOAD_MAX`, `ACCESS_LOG_ENABLED`, `TRUSTED_PROXIES`, `WEB_WORKERS`. Bedeutung und Standardwerte stehen in der
Egg-Anleitung `docs/eggs/web/README.md` des Hosting-Panels.

## Bauen und veröffentlichen

Über GitHub Actions: Workflow „Webserver-Image“. Er läuft automatisch, sobald auf `main` `VERSION`, `images/web/` oder
`eggs/` geändert wird, und legt danach das Release `v<VERSION>` mit der Egg-Datei an. Von Hand: Actions ›
„Webserver-Image“ › Run workflow, Variante „alle“ (mit Release) oder eine einzelne. Nach dem ersten Lauf unter Packages › `egopvp-web` › Package settings die Sichtbarkeit auf
**Public** stellen, sonst kann Wings das Image nicht ziehen. Für neue nginx- und PHP-Versionen den Workflow erneut
starten; Server bekommen das neue Image beim nächsten Neustart.

Ohne Actions direkt auf einer Node (Docker vorhanden). Wings nimmt das lokale Image, wenn das Ziehen aus der
Registry scheitert:

```bash
git clone --depth 1 https://github.com/NoobKeksTV/PterodactylEggs.git /tmp/pterodactyleggs
cd /tmp/pterodactyleggs/images/web
for v in 8.4 8.3 8.2; do docker build --pull --build-arg PHP_VERSION=$v -t ghcr.io/noobkekstv/egopvp-web:php$v .; done
docker build --pull --build-arg PHP_VERSION=none -t ghcr.io/noobkekstv/egopvp-web:static .
```

## Lokal testen

```bash
docker build --build-arg PHP_VERSION=8.3 -t egopvp-web:php8.3 images/web
mkdir -p /tmp/webtest/webroot && sudo chown -R 988:988 /tmp/webtest
docker run --rm -it --user 988:988 -v /tmp/webtest:/home/container \
  -e SERVER_PORT=8080 -e SERVER_MEMORY=1024 -p 8080:8080 egopvp-web:php8.3
```

## Versionierung

Die Version steht in `VERSION` und landet als Label `org.opencontainers.image.version` im Image.
