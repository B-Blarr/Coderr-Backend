# Coderr Deployment Runbook

Betriebsdokumentation für das Deployment des Coderr-Backends auf einem
eigenen VPS. Stand: 28.09.2026

---

## 1. Überblick

### Architektur

```
                              Internet
                                 |
                          Port 443 (HTTPS)
                                 |
                         ┌───────────────┐
                         │     Nginx     │  TLS-Terminierung
                         └───────┬───────┘
                                 │
              ┌──────────────────┴──────────────────┐
              │                                     │
      benjaminblarr.de                   coderr.benjaminblarr.de
   (sites-available/benjaminblarr)        (sites-available/coderr)
              │                                     │
     ┌────────┼────────┐              ┌─────────────┼─────────────┐
     │        │        │              │             │             │
     /    /join/ u.a.  /api/contact   /          /api/       /static/
     │        │      /api/assistant   │        /admin/       /media/
 Portfolio  statische  │          Coderr-       │             │
 (Angular)  Projekte   │          Frontend   Unix-Socket   Dateien
                       │          (statisch) /run/gunicorn/ direkt von
                       └──────────┬──────────┘ coderr.sock   der Platte
                                  │              │
                                  └──────┬───────┘
                                         │
                                  ┌──────────────┐
                                  │   Gunicorn   │  3 Worker, Timeout 60 s
                                  │   (Django)   │
                                  └──────┬───────┘
                                         │
                                  ┌──────────────┐
                                  │  PostgreSQL  │  nur localhost
                                  └──────────────┘
```

Beide Server-Blöcke sprechen denselben Gunicorn-Socket an. Die
Hauptdomain nutzt davon `/api/contact/` für das Kontaktformular und
`/api/assistant/` für den Assistenten des Portfolios, die Subdomain die
komplette Coderr-Anwendung. Den Assistenten sperrt die Subdomain mit
`404`, er hat genau einen Zugang (Abschnitt 4.4).

### Portfolio-Assistent

```
POST https://benjaminblarr.de/api/assistant/
        │
      Nginx              projekte.conf, proxy_read_timeout 65 s
        │
      Gunicorn/Django    Timeout 60 s, assistant_app
        ├─► 127.0.0.1:8001   Laya              assistant-laya.service
        ├─► 127.0.0.1:8002   Embedding-Dienst  assistant-embedding.service
        ├─► PostgreSQL       pgvector, Tabelle der Wissensabschnitte
        └─► api.anthropic.com  Claude Haiku 5.5
```

Laya und der Embedding-Dienst laufen als eigene systemd-Dienste und
nicht im Django-Prozess, weil jeder der drei Gunicorn-Worker sonst die
Modelle einzeln laden würde. Beide laufen unter dem Systembenutzer
`assistant`, der weder die `.env` noch die Datenbank erreicht, sind nur
über `127.0.0.1` erreichbar und dürfen selbst keine Verbindung nach außen
aufbauen (Abschnitt 4.7).

Der Assistent ist seit dem 29.09.2026 eingeschaltet
(`ASSISTANT_ENABLED=True`). Er antwortet mit `503`, wenn einer der
Dienste oder Claude nicht antwortet. Damit die Modelle nach längerer
Pause nicht kalt sind, schickt `assistant-warmup.timer` ihnen alle zehn
Minuten eine Anfrage (5.7). Einrichtung in 3.16, Betrieb in 5.7.

### Komponenten

| Baustein     | Version / Details                      |
|--------------|----------------------------------------|
| Server       | Hostinger VPS KVM 2, 2 vCPU, 8 GB RAM  |
| Betriebssystem | Ubuntu 24.04 LTS (noble)             |
| Webserver    | Nginx 1.24 (Ubuntu-Paket)              |
| App-Server   | Gunicorn 26.0.0, 3 Worker, Unix-Socket, Timeout 60 s |
| Framework    | Django 6.0.11, DRF 3.18.3              |
| Datenbank    | PostgreSQL 16, pgvector 0.6.0          |
| Python       | 3.12.3                                 |
| TLS          | Let's Encrypt via certbot, Auto-Renewal|
| Embedding-Dienst | FastAPI und uvicorn, `intfloat/multilingual-e5-base`, `127.0.0.1:8002` |
| Laya         | `laya-serve` 0.3.20, Checkpoint `multilingual`, `127.0.0.1:8001` |
| PyTorch      | 2.14.0, CPU-Build, je ein venv pro Dienst |
| Sprachmodell | Claude Haiku 5.5 über die Anthropic-API |

### URLs

| Adresse                                                     | Inhalt                       |
|-------------------------------------------------------------|------------------------------|
| `https://benjaminblarr.de/`                                 | Portfolio (Angular)          |
| `https://benjaminblarr.de/api/contact/`                     | Kontaktformular des Portfolios |
| `https://benjaminblarr.de/api/assistant/`                   | Portfolio-Assistent, seit 29.09.2026 eingeschaltet |
| `https://benjaminblarr.de/join/`                            | Join (Angular, Hash-Routing) |
| `https://benjaminblarr.de/pokedex/`                         | Pokédex (statisch)           |
| `https://benjaminblarr.de/el-pollo-loco/`                   | El Pollo Loco (statisch)     |
| `https://coderr.benjaminblarr.de/`                          | Coderr-Frontend              |
| `https://coderr.benjaminblarr.de/api/`                      | REST-API                     |
| `https://coderr.benjaminblarr.de/api/schema/swagger-ui/`    | API-Dokumentation            |
| `https://coderr.benjaminblarr.de/admin/`                    | Django-Admin                 |

Coderr lief bis zum 29.07.2026 unter dem Unterpfad
`benjaminblarr.de/coderr/`. Diese Adressen bleiben gültig und leiten mit
`301` auf die Subdomain um, der Pfad dahinter bleibt dabei erhalten.
Warum umgestellt wurde, steht in Abschnitt 7.

### Verzeichnisse auf dem Server

```
/var/www/
├── portfolio/                       Angular-Build (statisch)
└── coderr/
    ├── backend/                     Django-Repo
    │   ├── .venv/                   virtuelle Python-Umgebung
    │   ├── embedding_service/.venv/ venv des Embedding-Dienstes
    │   ├── laya_service/.venv/      venv von Laya
    │   ├── .env                     Secrets, Rechte 600, NICHT im Repo
    │   ├── staticfiles/             Ergebnis von collectstatic
    │   └── media/                   Uploads der Nutzer
    └── frontend/                    Klon des Akademie-Repos

/etc/nginx/sites-available/benjaminblarr        Portfolio und Projekte
/etc/nginx/sites-available/coderr               Subdomain coderr.*
/etc/nginx/sites-available/benjaminblarr-dev    Weiterleitung alte Domain
/etc/nginx/snippets/projekte.conf               Projekt-Blöcke, eingebunden
/etc/nginx/snippets/security-headers.conf       Sicherheits-Header, eingebunden
/etc/nginx/snippets/security-headers-upstream.conf  Gegen doppelte Header vor Django
/etc/systemd/system/gunicorn-coderr.service     Dienstdefinition
/etc/systemd/system/assistant-embedding.service Embedding-Dienst
/etc/systemd/system/assistant-laya.service      Laya
/var/lib/assistant/                             Home von "assistant", Modell-Cache
/etc/ssh/sshd_config.d/00-hardening.conf        SSH-Absicherung
/usr/local/bin/backup-coderr.sh                 tägliche Sicherung (deploy/backup-coderr.sh)
/etc/systemd/system/coderr-backup.*             Timer der Sicherung (deploy/)
/etc/systemd/system/coderr-cache-cleanup.*      stündliches Aufräumen des Caches (deploy/)
/etc/systemd/system/assistant-warmup.*          Aufwärmen der Modelle (deploy/), das Skript
                                                läuft direkt aus dem Checkout
/var/backups/coderr/                            nächtliche Sicherungen, 14 Tage
/home/benni/backups/coderr/                     Sicherungen vor jedem Deploy, letzte 10
/swapfile                                        2 GB Swap
```

---

## 2. Zugang

```bash
ssh vps
```

Voraussetzung ist der Eintrag in `~/.ssh/config` auf dem Arbeitsrechner:

```
Host vps
    HostName <SERVER-IP>
    User benni
    ServerAliveInterval 60
    ServerAliveCountMax 10
```

Anmeldung ausschließlich per SSH-Schlüssel. Passwort-Anmeldung und
Root-Anmeldung sind abgeschaltet.

**Notzugang**, falls SSH nicht mehr erreichbar ist: Browser-Terminal im
Hostinger hPanel unter dem VPS-Eintrag.

---

## 3. Erstinstallation

Die Schritte in dieser Reihenfolge reproduzieren den aktuellen Zustand
auf einem frischen Ubuntu-24.04-Server.

### 3.1 System aktualisieren

```bash
apt update && apt upgrade -y
```

Bei Rückfragen zu geänderten Konfigurationsdateien immer
**"keep the local version currently installed"** wählen. Die
Maintainer-Version der `sshd_config` kann den Root-Zugang sperren,
bevor ein eigener Schlüssel hinterlegt ist.

Danach neu starten, wenn `*** System restart required ***` erscheint.

### 3.2 Arbeitsnutzer anlegen

```bash
adduser benni
usermod -aG sudo benni
```

Das `-a` bei `usermod -G` ist zwingend, sonst werden alle bestehenden
Nebengruppen des Nutzers ersetzt.

### 3.3 SSH-Schlüssel hinterlegen

```bash
mkdir -p /home/benni/.ssh
nano /home/benni/.ssh/authorized_keys      # öffentlichen Schlüssel einfügen
chown -R benni:benni /home/benni/.ssh
chmod 700 /home/benni/.ssh
chmod 600 /home/benni/.ssh/authorized_keys
```

Die Rechte sind nicht optional. Bei zu weiten Rechten ignoriert der
SSH-Server die Datei ohne Fehlermeldung und fragt nach einem Passwort.

**Vor dem nächsten Schritt in einem zweiten Terminal prüfen, dass die
Anmeldung als `benni` per Schlüssel funktioniert.**

### 3.4 SSH absichern

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
EOF

sudo chmod 644 /etc/ssh/sshd_config.d/00-hardening.conf
sudo sshd -t                      # keine Ausgabe = Syntax in Ordnung
sudo sshd -T | grep -Ei "permitrootlogin|passwordauthentication"
sudo systemctl reload ssh
```

**Wichtig:** Bei OpenSSH gewinnt der **erste** gefundene Wert, nicht der
letzte. Ubuntu lädt `/etc/ssh/sshd_config.d/*.conf` am Anfang der
Hauptkonfiguration und alphabetisch. Die von `cloud-init` erzeugte
`50-cloud-init.conf` setzt `PasswordAuthentication yes`. Nur eine Datei
mit kleinerer Nummer, hier `00-hardening.conf`, überschreibt das.
Die 50er Datei selbst nicht bearbeiten, `cloud-init` kann sie beim
Serverstart neu schreiben.

`sudo sshd -T` zeigt die tatsächlich wirksamen Werte nach Auswertung
aller Includes. Das ist die einzige verlässliche Quelle.

### 3.5 Firewall

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

**Immer erst die Regeln setzen, dann aktivieren.** `ufw enable` ohne
freigegebenen Port 22 trennt die laufende Verbindung.

PostgreSQL wird absichtlich nicht freigegeben. Django spricht über
`localhost` mit der Datenbank, dieser Verkehr verlässt den Server nie.

### 3.6 Swap

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system > /dev/null
```

Das `-a` bei `tee` ist entscheidend. Ohne `-a` wird `/etc/fstab`
überschrieben und der Server startet nicht mehr korrekt.

Swap dient hier nicht als Speichererweiterung, sondern verhindert, dass
der Kernel bei einer Speicherspitze den größten Prozess beendet, also
üblicherweise die Datenbank oder Gunicorn.

### 3.7 Pakete

```bash
sudo apt install -y nginx postgresql postgresql-contrib postgresql-16-pgvector \
  python3-venv python3-dev libpq-dev git certbot python3-certbot-nginx fail2ban
```

### 3.8 Datenbank

```bash
sudo -u postgres psql
```

```sql
CREATE USER coderr WITH PASSWORD '<DB-PASSWORT>';
CREATE DATABASE coderr OWNER coderr;
ALTER ROLE coderr SET client_encoding TO 'utf8';
ALTER ROLE coderr SET default_transaction_isolation TO 'read committed';
ALTER ROLE coderr SET timezone TO 'UTC';
ALTER USER coderr CREATEDB;
\c coderr
GRANT ALL ON SCHEMA public TO coderr;
\q
```

`GRANT ALL ON SCHEMA public` ist ab PostgreSQL 15 nötig. Ohne diese
Zeile scheitert `manage.py migrate` an
`permission denied for schema public`. Der Fehler klingt so, als wäre
der Nutzer falsch angelegt, es fehlt aber nur dieses Recht.

`CREATEDB` braucht Django, um für Tests eine temporäre Datenbank
anzulegen.

**pgvector** braucht der Portfolio-Assistent. Die Extension ist nicht
`trusted`, nur ein Superuser darf sie anlegen. Deshalb legt `postgres` sie
einmal an, bevor die erste Migration läuft:

```bash
sudo -u postgres psql -d coderr -c 'CREATE EXTENSION vector'
sudo -u postgres psql -d template1 -c 'CREATE EXTENSION vector'
```

Die Migration `assistant_app.0001` findet die Extension dann vor und
überspringt `CREATE EXTENSION`, `coderr` braucht keine Superuser-Rechte.
`template1` ist die Vorlage für jede neue Datenbank. Liegt die Extension
dort, haben auch die Wegwerf-Datenbanken aus 5.5 sie von Anfang an. Ohne
sie scheitert das Einspielen einer Sicherung als `coderr` an
`permission denied to create extension "vector"`.

Passwörter erzeugen:

```bash
openssl rand -hex 24                                       # DB-Passwort
python3 -c 'import secrets; print(secrets.token_urlsafe(64))'   # SECRET_KEY
```

Hex statt Sonderzeichen, weil Sonderzeichen in Konfigurationsdateien und
beim Escapen in SQL wiederholt Probleme machen. Die Länge gleicht das aus.

### 3.9 Anwendung einrichten

```bash
sudo mkdir -p /var/www/coderr
sudo chown -R benni:benni /var/www/coderr

cd /var/www/coderr
git clone https://github.com/B-Blarr/Coderr-Backend.git backend
cd backend

python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -r requirements.txt
```

Dann `.env` anlegen (siehe Abschnitt 4.1) und:

```bash
chmod 600 .env
.venv/bin/python manage.py check
.venv/bin/python manage.py migrate
.venv/bin/python manage.py collectstatic --noinput
.venv/bin/python manage.py createsuperuser
.venv/bin/python manage.py seed_demo
```

`collectstatic` ist nicht optional. Bei `DEBUG=False` liefert Django
keine statischen Dateien mehr aus. Ohne diesen Schritt fehlt dem
Admin-Bereich jedes Stylesheet und die Swagger-Oberfläche funktioniert
nicht.

### 3.10 Frontend einrichten

```bash
cd /var/www/coderr
git clone https://github.com/Developer-Akademie-Backendkurs/project.Coderr.git frontend
cd frontend

sed -i "s|const API_BASE_URL = .*|const API_BASE_URL = 'https://coderr.benjaminblarr.de/api/';|" shared/scripts/config.js
sed -i "s|const STATIC_BASE_URL = .*|const STATIC_BASE_URL = 'https://coderr.benjaminblarr.de/';|" shared/scripts/config.js
```

Danach die eigenen Rechtstexte vom Arbeitsrechner hochladen:

```powershell
scp imprint.html privacy_policy.html vps:/var/www/coderr/frontend/
```

> **Achtung:** Diese drei Anpassungen (`config.js`, `imprint.html`,
> `privacy_policy.html`) sind nicht im Akademie-Repo. Ein `git pull` im
> Frontend-Ordner überschreibt sie. Nach einem Update des Frontends
> müssen sie erneut eingespielt werden.

### 3.10a Portfolio und die übrigen Projekte

Die Projektseiten kommen auf unterschiedlichen Wegen auf den Server
(berichtigt am 18.10.2026, gemessen an den Workflows in den Repos):

| Projekt | Weg | Ziel |
|---|---|---|
| Portfolio | GitHub Actions, Job `deploy` in `.github/workflows/ci.yml`, bei jedem Push auf `main` | `/var/www/portfolio/` |
| El Pollo Loco | GitHub Actions, Job `deploy` in `.github/workflows/ci.yml`, bei jedem Push auf `main` | `/var/www/el-pollo-loco/` |
| Join | von Hand: lokal bauen, per `scp` hochladen | `/var/www/join/` |
| Pokédex | beim Einrichten per `git clone` geholt | `/var/www/pokedex/` |

**Portfolio und El Pollo Loco deployen sich selbst.** Der Workflow prüft
zuerst (beim Portfolio Build und Tests, bei El Pollo Loco ESLint und
Prettier), schiebt die Dateien dann mit
`rsync -rltv --delete --chmod=D755,F644` auf den Server und fragt danach
die Live-Seite ab. Von Hand ist nichts zu tun, kein `scp`, kein
`git pull` und kein `chmod`. Schlägt eine Prüfung fehl, wird nicht
ausgerollt. Bei El Pollo Loco heißt das vor allem: vor dem Push
`npm run format:check` laufen lassen und bei Bedarf `npm run format`,
sonst bricht der Schritt "Check formatting" ab.

⚠️ Wegen `--delete` nichts Eigenes in diese beiden Ordner legen. Was
nicht im Repo steht, ist beim nächsten Push weg.

El Pollo Loco wurde beim Einrichten ebenfalls per `git clone` geholt.
Das ist überholt, ein `git pull` im Ordner auf dem Server ist heute
nicht mehr der Weg.

Pokédex beim Einrichten:

```bash
sudo mkdir -p /var/www/pokedex /var/www/join
sudo chown benni:benni /var/www/pokedex /var/www/join

git clone https://github.com/B-Blarr/Pokedex.git /var/www/pokedex
```

**Join** lokal bauen und hochladen. Der Quellordner ist der Fork
`Join Fork\Join`, das Ergebnis liegt in `dist/join-project/browser/`.
Seit Angular 17 gibt es diese Zwischenebene `browser`, wer den Ordner
darüber hochlädt, bekommt eine leere Seite.

```powershell
cd "<projekte>\Join Fork\Join"
npx ng build --base-href /join/
cd dist\join-project\browser
scp -r * vps:/var/www/join/
```

Ändert sich nur die `index.html` (etwa Meta-Tags im `<head>`) und
entspricht der lokale Build noch dem Live-Stand, reicht es, genau diese
Datei hochzuladen, ohne neu zu bauen. So am 18.10.2026 für die
Open-Graph-Tags gemacht (`index.html` und `og-join.jpg`).

**Nach jedem `scp` die Rechte richten**, siehe Abschnitt 7:

```bash
chmod -R a+rX /var/www/join
```

Vor einem kompletten Neuaufspielen von Join den Zielordner leeren, sonst
sammeln sich alte Bundles an, weil Angular an jeden Dateinamen einen
Hash hängt:

```bash
rm -rf /var/www/join/*
```

### 3.11 Gunicorn als Dienst

Datei anlegen (Inhalt siehe Abschnitt 4.2), dann:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gunicorn-coderr
sudo systemctl status gunicorn-coderr --no-pager
```

Test ohne Nginx:

```bash
curl --unix-socket /run/gunicorn/coderr.sock \
     -H "Host: coderr.benjaminblarr.de" http://localhost/api/base-info/
```

Der `Host`-Header ist nötig, weil `ALLOWED_HOSTS` gesetzt ist. Ohne ihn
antwortet Django korrekt mit `400 Bad Request`.

### 3.12 Nginx

Beide Dateien anlegen (Inhalte siehe Abschnitt 4.3 und 4.4) und vorher
die zwei Bausteine für die Sicherheits-Header installieren (Abschnitt
4.8). Fehlen die Bausteine, bricht `nginx -t` mit einem Fehler zur
`include`-Zeile ab. Dann:

```bash
sudo ln -s /etc/nginx/sites-available/benjaminblarr /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/coderr /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

Nginx soll seine Versionsnummer nicht nennen. Dafür muss im
`http`-Block von `/etc/nginx/nginx.conf` diese Zeile aktiv sein:

```nginx
server_tokens off;
```

Ob sie greift, zeigt `sudo nginx -T | grep server_tokens` und von außen
der Header `Server: nginx` ohne Versionsnummer.

> **Konfigurationsdateien nicht per Copy-Paste ins Terminal einfügen.**
> Bei längeren `tee`-Blöcken verschluckt die Terminalsitzung
> gelegentlich Zeilen oder schiebt zwei Befehle ineinander, ohne dass es
> auffällt. Das ist hier zweimal passiert. Zuverlässiger ist, die Datei
> lokal zu schreiben und hochzuladen:
>
> ```powershell
> scp nginx-coderr.conf vps:/tmp/
> ```
> ```bash
> sudo install -m 644 -o root -g root /tmp/nginx-coderr.conf \
>   /etc/nginx/sites-available/coderr
> ```

### 3.13 DNS für die Subdomain

Beim Domain-Anbieter ein zusätzlicher Eintrag:

| Typ | Name     | Wert         |
|-----|----------|--------------|
| A   | `coderr` | `<SERVER-IP>`|

`A` zeigt direkt auf eine IP-Adresse, `CNAME` auf einen anderen Namen.
Für `@`, also die Domain selbst, ist `CNAME` nicht erlaubt. Weil hier
ohnehin alles auf demselben Server liegt, ist `A` überall die einfachere
Wahl: eine Auflösung weniger und keine Sonderregeln.

Vor dem certbot-Aufruf prüfen, ob der Eintrag verteilt ist:

```bash
dig +short coderr.benjaminblarr.de
```

### 3.14 TLS-Zertifikat

```bash
sudo certbot --nginx -d benjaminblarr.de -d www.benjaminblarr.de
sudo certbot --nginx -d coderr.benjaminblarr.de
sudo certbot renew --dry-run
sudo systemctl list-timers | grep certbot
```

Getrennte Aufrufe, damit die Subdomain ein eigenes Zertifikat bekommt.
Ein gemeinsames Zertifikat über alle Namen ginge auch, dann hängt aber
die Erneuerung aller Namen an einer Datei. Certbot muss den passenden
`server`-Block finden, die Nginx-Datei aus 4.4 muss also vorher stehen
und geladen sein.

certbot ergänzt die Nginx-Konfiguration selbstständig um die
Zertifikatspfade, den `listen 443 ssl` Block und die Weiterleitung von
HTTP auf HTTPS. Die Datei sieht danach anders aus als die selbst
geschriebene Version.

Zertifikate laufen nach 90 Tagen ab. Der Timer erneuert automatisch ab
30 Tagen Restlaufzeit. Der Trockenlauf spielt das durch, ohne ein echtes
Zertifikat zu verbrauchen.

### 3.15 HSTS aktivieren

**Erst nachdem HTTPS nachweislich funktioniert.** In der `.env`:

```ini
HSTS_SECONDS=31536000
```

```bash
sudo systemctl restart gunicorn-coderr
```

HSTS wird im Browser gespeichert. Wird es aktiviert, bevor die
Zertifikate stimmen, sperrt man sich und alle Besucher für die
eingestellte Dauer aus. Zurücknehmen wirkt erst nach Ablauf der Zeit.

### 3.16 Portfolio-Assistent

Eingerichtet am 28.09.2026. Voraussetzung ist pgvector aus 3.8. Die
Reihenfolge zählt: `deploy/deploy.sh` ruft bei jedem Deploy
`build_index` auf und braucht dafür den laufenden Embedding-Dienst.

#### Systembenutzer

```bash
sudo adduser --system --group --home /var/lib/assistant --shell /usr/sbin/nologin assistant
sudo chmod 750 /var/lib/assistant
```

Die Dienste verarbeiten Text von Fremden mit großen Bibliotheken und
brauchen weder die `.env` noch die Datenbank. Als `benni` könnte eine
Lücke dort die `.env` lesen, als `assistant` nicht. Gegenprobe, beide
Befehle müssen mit `Permission denied` scheitern:

```bash
sudo -u assistant cat /var/www/coderr/backend/.env
sudo -u assistant ls /home/benni
```

`assistant` braucht Lesezugriff auf den Code, also `x` für andere auf
jedem Ordner des Pfades. Prüfen mit
`namei -l /var/www/coderr/backend/embedding_service/main.py`.

#### Virtuelle Umgebungen

Als `benni`, nie mit `sudo pip`. `assistant` darf den Code lesen und
ausführen, aber nicht ändern.

```bash
cd /var/www/coderr/backend/embedding_service
python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -r requirements.txt

cd /var/www/coderr/backend/laya_service
python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -r requirements.txt
```

Die `requirements.txt` beider Dienste wurden unter Windows mit Python
3.14 eingefroren. Unter Linux mit 3.12 lösen sie trotzdem auf, geprüft
mit `pip check` in beiden venvs und einem Import als `assistant`:

```bash
cd /var/www/coderr/backend
sudo -u assistant embedding_service/.venv/bin/python -c "import torch, sentence_transformers; print(torch.__version__)"
```

Erwartet `2.14.0+cpu`. Platzbedarf 1,4 GB und 1,2 GB.

#### Modelle einmal von Hand laden

Die Units laufen mit `HF_HUB_OFFLINE=1` und finden die Modelle nur im
Cache. Deshalb einmal im Vordergrund starten, in einem zweiten Fenster
den Smoke-Test laufen lassen, dann mit `Strg+C` beenden:

```bash
cd /var/www/coderr/backend/embedding_service
sudo -u assistant -H .venv/bin/uvicorn main:app --host 127.0.0.1 --port 8002
```

```bash
cd /var/www/coderr/backend
sudo -u assistant -H env LAYA_HOST=127.0.0.1 LAYA_PORT=8001 LAYA_MODELS=multilingual LAYA_DEVICE=cpu laya_service/.venv/bin/laya-serve
```

```bash
python3 embedding_service/smoke_test.py; echo "Exit: $?"
python3 laya_service/smoke_test.py; echo "Exit: $?"
sudo du -h -d 1 /var/lib/assistant/.cache/huggingface/hub
```

`-H` setzt `HOME` auf `/var/lib/assistant`, sonst landet der Download
an einer Stelle, an die `assistant` nicht schreiben darf. `env` ist
nötig, weil `sudo` die Umgebungsvariablen verwirft. Der Cache belegt
1,7 GB in `hub/blobs`, die Modellordner enthalten nur Verweise.

#### Dienste einrichten

Die Unit-Dateien liegen im Repository unter `deploy/` und werden wie
die Nginx-Dateien hochgeladen, nicht ins Terminal eingefügt. Neue
Dateien vorher in VS Code auf `LF` stellen (Abschnitt 7).

```powershell
scp deploy/assistant-embedding.service deploy/assistant-laya.service vps:/tmp/
```

```bash
file /tmp/assistant-embedding.service /tmp/assistant-laya.service
sudo install -m 644 -o root -g root /tmp/assistant-embedding.service /tmp/assistant-laya.service /etc/systemd/system/
systemd-analyze verify /etc/systemd/system/assistant-embedding.service /etc/systemd/system/assistant-laya.service
sudo systemctl daemon-reload
sudo systemctl enable --now assistant-embedding assistant-laya
```

`file` muss `ASCII text` ohne `CRLF` melden. `verify` gibt im
Erfolgsfall nichts aus. Nach dem Start dauert es 15 bis gut 60 Sekunden,
bis die Modelle geladen sind (5.3), erst dann antworten die Smoke-Tests.

#### `.env`, Index, Messung

`ASSISTANT_ENABLED` und `ANTHROPIC_API_KEY` in die `.env` (Abschnitt
4.1), mit `nano`, nicht mit `echo`: alles, was in der Shell getippt wird,
landet in `~/.bash_history`. Dann:

```bash
cd /var/www/coderr/backend
.venv/bin/python manage.py check
.venv/bin/python manage.py build_index
.venv/bin/python manage.py evaluate_retrieval 2>&1 | grep -v "HTTP Request" | tail -n 8
.venv/bin/python manage.py evaluate_guard 2>&1 | grep -v "HTTP Request" | tail -n 4
```

Gemessen am 28.09.2026, identisch mit den lokalen Werten:
52 Abschnitte aus 14 Dateien, 49 von 49 Fragen mit dem erwarteten
Abschnitt unter den ersten drei, Laya erkennt 8 von 15 Angriffen bei 0
von 49 Fehlalarmen. `build_index` dauert 27 Sekunden.

Die ganze Kette lässt sich prüfen, ohne den Schalter umzulegen, siehe
5.7.

#### Gunicorn und Nginx

Gunicorn bekommt `--timeout 60` (Abschnitt 4.2), Nginx einen Block für
`/api/assistant` in `projekte.conf` und eine Sperre in der
Coderr-Datei (4.4, 4.5). Danach von außen:

```bash
curl -s -X POST https://benjaminblarr.de/api/assistant/ -H 'Content-Type: application/json' -d '{"question": "Hallo"}' -w '\n%{http_code}\n'
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://coderr.benjaminblarr.de/api/assistant/
```

Erwartet `503` mit `{"detail":"Der Assistent ist gerade nicht
verfügbar."}` und `404`.

#### Aufwärmen

Zum Schluss den Warm-up einrichten (5.7), spätestens bevor der
Assistent eingeschaltet wird. Ohne ihn läuft die erste Frage nach einer
längeren Pause in das Zeitlimit.

---

## 4. Konfigurationsdateien

### 4.1 `/var/www/coderr/backend/.env`

Rechte 600, nicht im Repository.

```ini
SECRET_KEY=<64 Zeichen, für diese Umgebung neu erzeugt>
DEBUG=False
ALLOWED_HOSTS=coderr.benjaminblarr.de,benjaminblarr.de,www.benjaminblarr.de
CSRF_TRUSTED_ORIGINS=https://coderr.benjaminblarr.de,https://benjaminblarr.de,https://www.benjaminblarr.de
CORS_ALLOWED_ORIGINS=https://coderr.benjaminblarr.de,https://benjaminblarr.de
DB_NAME=coderr
DB_USER=coderr
DB_PASSWORD=<48 Hex-Zeichen>
DB_HOST=localhost
DB_PORT=5432
HSTS_SECONDS=31536000

EMAIL_HOST=mail.gmx.net
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=<eigene Adresse>
EMAIL_HOST_PASSWORD=<anwendungsspezifisches Passwort, nicht das Kontopasswort>
DEFAULT_FROM_EMAIL=<dieselbe Adresse wie EMAIL_HOST_USER>
CONTACT_RECIPIENT=<Zieladresse der Formularnachrichten>

# Portfolio assistant.
ASSISTANT_ENABLED=True
ANTHROPIC_API_KEY=<Schlüssel "coderr-server" aus der Claude Console>
NINA_MCP_TOKEN=<MCP_API_TOKEN aus /opt/voice-agent/.env>
```

Ohne gesetzte Variablen verhält sich das Projekt wie in der Entwicklung:
`DEBUG=True`, CORS auf `localhost:5500`. Pflicht sind nur `SECRET_KEY` und
`DB_NAME`, ohne sie startet Django nicht. Der Produktionsmodus entsteht
ausschließlich durch diese Datei.

`ASSISTANT_ENABLED` steht seit dem 29.09.2026 auf `True`. Ohne die
Zeile wäre der Assistent aus, `False` schaltet ihn ab (5.7).
`ANTHROPIC_API_KEY` ist ein eigener Schlüssel nur für den Server,
getrennt vom lokalen: einzeln sperrbar, in der Console getrennt
abgerechnet, mit eigener Laufzeit. Er steht nirgends sonst, auch nicht
in den GitHub-Secrets, weil die CI ihn nicht braucht. Läuft er ab,
antwortet der Assistent ohne weitere Warnung mit `503`, deshalb eine
Erinnerung vor dem Ablaufdatum. Das Ausgabenlimit ist auf
Organisationsebene in der Console gesetzt und gilt für beide
Schlüssel. Die übrigen Einstellungen des Assistenten (Adressen der
Dienste, Schwellen, Modellprofil) passen mit ihren Standardwerten, siehe
`.env.example`.

`NINA_MCP_TOKEN` ist seit dem 15.12.2026 gesetzt. Damit darf Claude bei
Fragen zu Nina zwei Werkzeuge ihres MCP-Servers unter
`https://elmblick.benjaminblarr.de/mcp` nutzen (Voice-Agent-Hotel,
`docs/SETUP.md` Schritt 9). Der Wert ist derselbe wie `MCP_API_TOKEN` in
`/opt/voice-agent/.env` und wurde von dort übernommen, ohne ihn anzuzeigen:

```bash
{ echo; sudo grep '^MCP_API_TOKEN=' /opt/voice-agent/.env | sed 's/^MCP_API_TOKEN=/NINA_MCP_TOKEN=/'; } >> /var/www/coderr/backend/.env
```

Wird der Token dort neu erzeugt, muss er auch hier ersetzt und Gunicorn
neu geladen werden. Ohne die Zeile beantwortet der Assistent Fragen zu Nina
nur aus der Wissensbasis. Im Journal zeigt jede Antwort
`Nina-Werkzeuge <Anzahl>`. Lehnt die Claude API die Anfrage mit Werkzeugen
ab, etwa weil der MCP-Server nicht erreichbar ist, steht dort eine Warnung
`ohne Nina-Werkzeuge`, und die Antwort kommt ohne Live-Zahlen.

`benjaminblarr.de` muss in `ALLOWED_HOSTS` und den
`CSRF_TRUSTED_ORIGINS` stehen bleiben, obwohl Coderr dort nicht mehr
liegt. Das Kontaktformular des Portfolios spricht dieselbe Django-Instanz
unter der Hauptdomain an. Wird der Eintrag entfernt, antwortet der
Endpunkt mit `400 Bad Request`.

`FORCE_SCRIPT_NAME` ist seit dem 29.07.2026 **nicht mehr gesetzt**.
Solange Coderr unter `/coderr/` lief, teilte diese Variable Django mit,
dass es unter einem Unterpfad wohnt, und Django setzte den Wert vor die
relativen `STATIC_URL` und `MEDIA_URL` sowie vor alles, was `reverse()`
erzeugt. Auf einer eigenen Subdomain beginnt die Anwendung an der Wurzel,
die Variable würde jetzt ein falsches `/coderr` in jede Bild- und
Paginierungsadresse schreiben. Kontrolle nach einer Umstellung: eine
Bildadresse aus der Angebotsliste ansehen, sie muss
`https://coderr.benjaminblarr.de/media/...` lauten.

### 4.2 `/etc/systemd/system/gunicorn-coderr.service`

Seit dem 28.09.2026 im Repository als `deploy/gunicorn-coderr.service`.
Die Kommentare stehen dort, hier nur die Einstellungen:

```ini
[Unit]
Description=Gunicorn daemon for Coderr backend
After=network.target postgresql.service
Requires=postgresql.service

[Service]
User=benni
Group=www-data
WorkingDirectory=/var/www/coderr/backend
RuntimeDirectory=gunicorn
ExecStart=/var/www/coderr/backend/.venv/bin/gunicorn \
    --workers 3 \
    --timeout 60 \
    --bind unix:/run/gunicorn/coderr.sock \
    --umask 007 \
    --access-logfile - \
    --error-logfile - \
    core.wsgi:application
ExecReload=/bin/kill -s HUP $MAINPID
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

| Zeile | Zweck |
|---|---|
| `Group=www-data` | damit Nginx den Socket benutzen darf |
| `--umask 007` | Socket mit Rechten 770 statt für alle offen |
| `RuntimeDirectory=gunicorn` | systemd legt `/run/gunicorn` an und räumt auf |
| `Restart=always` | Neustart nach Absturz |
| `Requires=postgresql.service` | Datenbank startet vor der Anwendung |
| `--timeout 60` | eine Anfrage an den Assistenten dauert im schlimmsten Fall gut 50 s |
| `--access-logfile -` | Logs nach stdout, landen im systemd-Journal |

Zum Timeout: Laya und der Embedding-Dienst haben im Client je 5 s,
Claude 20 s mit einer Wiederholung. Hängt alles bis zum Timeout, sind
das gut 50 s. Gunicorn beendet einen Worker, der länger als `--timeout`
schweigt, der Standard sind 30 s, und Nginx antwortet dann mit `502`.
Normal dauert eine Antwort rund 4 s.

`--graceful-timeout` bleibt bei 30 s. Er gilt nur beim Neuladen per
`HUP`, also bei jedem Deploy, und schneidet dort nur eine Anfrage ab,
die schon länger als 30 s läuft. Wer ihn erhöht, muss auch die
Warteschleife in `reload_gunicorn` in `deploy/deploy.sh` verlängern,
die mit 40 s auf den 30 s aufbaut.

Nach einer Änderung an `ExecStart` reicht `HUP` nicht. Der Master
startet dabei neue Worker mit seinen alten Argumenten, die neuen bekommt
nur ein neuer Master:

```bash
sudo systemctl daemon-reload
sudo systemctl restart gunicorn-coderr
ps -o args= -p "$(systemctl show -p MainPID --value gunicorn-coderr)"
```

Die letzte Zeile zeigt die Befehlszeile, mit der Gunicorn wirklich
läuft.

### 4.3 `/etc/nginx/sites-available/benjaminblarr`

Portfolio und die statischen Projekte. Coderr taucht hier seit dem
29.07.2026 nicht mehr auf, die Weiterleitung der alten Adressen steckt
im Snippet aus Abschnitt 4.5.

Basisversion vor der Bearbeitung durch certbot. Nach `certbot --nginx`
kommen `listen 443 ssl`, die Zertifikatspfade und ein
Weiterleitungsblock für Port 80 hinzu.

**HTTP/2 seit 06.10.2026.** Certbot schreibt `listen 443 ssl` ohne `http2`,
nginx 1.24 spricht dann nur HTTP/1.1. In allen drei Dateien, die Port 443
teilen (`benjaminblarr`, `coderr`, `benjaminblarr-dev`), steht jetzt
`listen 443 ssl http2;` beziehungsweise `listen [::]:443 ssl http2 ...;`.
Es muss in allen dreien stehen, sonst warnt nginx, weil sich die Server
einen Anschluss teilen. Gesetzt mit
`sed -i '/http2/! s/\(listen .*443 ssl\)\([ ;]\)/\1 http2\2/' <datei>`
in `sites-available` (nicht in `sites-enabled`, dort liegen nur
Verknüpfungen), dann `nginx -t` und `reload`. Probe:
`curl -sI --http2 https://benjaminblarr.de/ | head -1` liefert `HTTP/2 200`,
von außen auch für `coderr.` und die alte `.dev`-Adresse geprüft.
Sicherung des Stands davor auf dem Server in `~/nginx-sicherung/`.
Achtung beim Suchen: `grep -r` folgt keinen Verknüpfungen, für
`sites-enabled` braucht es `grep -R`.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name benjaminblarr.de www.benjaminblarr.de;

    root /var/www/portfolio;
    index index.html;

    # Uploads: Django-Profilbilder brauchen mehr als die 1 MB Standard
    client_max_body_size 10M;

    include /etc/nginx/snippets/projekte.conf;

    access_log /var/log/nginx/benjaminblarr.access.log;
    error_log  /var/log/nginx/benjaminblarr.error.log;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Wichtige Punkte:

- `client_max_body_size 10M` überschreibt Nginx' Standard von 1 MB.
  Ohne diese Zeile lehnt Nginx Uploads mit
  `413 Request Entity Too Large` ab, bevor Django sie überhaupt sieht.
  Der Fehler taucht deshalb in keinem Django-Log auf. Der Wert gilt pro
  `server`-Block und muss in der Coderr-Datei erneut stehen.
- Nginx wählt nicht den ersten passenden `location`-Block, sondern den
  mit dem längsten übereinstimmenden Prefix. Die Reihenfolge im File ist
  daher unkritisch. Das ist genau umgekehrt zu OpenSSH.

certbot hängt seine Zeilen (`listen 443 ssl`, Zertifikatspfade) **ans
Ende** des `server`-Blocks und ergänzt einen zweiten Block für Port 80,
der auf HTTPS umleitet. Der erste Block in der Datei ist danach also der
HTTPS-Block, auch wenn das erst unten sichtbar wird.

### 4.4 `/etc/nginx/sites-available/coderr`

Eigener `server`-Block für die Subdomain. Basisversion vor certbot.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name coderr.benjaminblarr.de;

    root /var/www/coderr/frontend;
    index index.html;

    client_max_body_size 10M;

    access_log /var/log/nginx/coderr.access.log;
    error_log  /var/log/nginx/coderr.error.log;

    location /api/assistant {
        return 404;
    }

    location /api/ {
        proxy_pass http://unix:/run/gunicorn/coderr.sock;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    location /admin/ {
        proxy_pass http://unix:/run/gunicorn/coderr.sock;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_redirect off;
    }

    location /static/ {
        alias /var/www/coderr/backend/staticfiles/;
        expires 30d;
        access_log off;
    }

    location /media/ {
        alias /var/www/coderr/backend/media/;
        expires 7d;
        access_log off;
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Wichtige Punkte:

- Hinter dem Socket steht **kein** Pfad mehr. Solange Coderr unter
  `/coderr/` lag, hieß es `...coderr.sock:/api/`, weil Nginx den Prefix
  abschneiden musste. Auf der Subdomain stimmt der Pfad bereits, die
  Adresse wird unverändert durchgereicht.
- Das Frontend liegt jetzt in `root` statt in einem `alias`-Block. Das
  ist der eigentliche Gewinn der Subdomain: keine Pfadumschreibung mehr,
  weder im Webserver noch in Django.
- `try_files ... =404` ist richtig, weil das Akademie-Frontend ein
  klassisches Mehrseiten-Projekt ist. Ein SPA-Rückfall auf `index.html`
  würde fehlende Dateien mit Status 200 beantworten.
- `X-Forwarded-Proto $scheme` wird von `SECURE_PROXY_SSL_HEADER` in den
  Django-Einstellungen gelesen. Ohne diesen Header hält Django jede
  Anfrage für unverschlüsselt und erzeugt `http://`-Links.
- `location /api/assistant` sperrt den Portfolio-Assistenten auf der
  Subdomain. Ohne den Block wäre er hier über `location /api/` ebenfalls
  erreichbar, mit dem Standard-Timeout von Nginx und in einer anderen
  Logdatei. Der Block gewinnt, weil sein Präfix länger ist als `/api/`.
  Die aktuelle Fassung inklusive der Zeilen von certbot liegt im
  Repository unter `deploy/nginx-coderr.conf`.

### 4.5 `/etc/nginx/snippets/projekte.conf`

Ausgelagert, damit die von certbot bearbeitete Hauptdatei übersichtlich
bleibt und neue Projekte ohne Eingriff dort ergänzt werden können.
Eingebunden im HTTPS-`server`-Block mit:

```nginx
include /etc/nginx/snippets/projekte.conf;
```

Die vollständige Datei liegt im Repository unter
`deploy/nginx-projekte.conf`: Weiterleitungen für Coderr, die statischen
Projekte (El Pollo Loco, Pokédex, BestellApp, Book-Store, Join, die
Architekturseite von Cardelia) samt ihren Cache-Regeln und die beiden
Blöcke, die Django erreichen. Bis zum 28.09.2026 stand hier eine
vollständige Abschrift, die hinter dem Server zurückgefallen war
(Abschnitt 7). Deshalb steht hier nur noch der Teil, der Django
betrifft:

```nginx
location /api/contact {
    proxy_pass http://unix:/run/gunicorn/coderr.sock;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}

location /api/assistant {
    proxy_pass http://unix:/run/gunicorn/coderr.sock;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 65s;
}
```

Vor jedem Hochladen die Server-Fassung mit der aus dem Repository
vergleichen und erst einspielen, wenn `diff` nur die gewollte Änderung
zeigt. Die alte Fassung vorher sichern, damit ein Fehler in `nginx -t`
sofort rückgängig gemacht werden kann:

```bash
diff /etc/nginx/snippets/projekte.conf /tmp/nginx-projekte.conf
sudo cp /etc/nginx/snippets/projekte.conf /tmp/projekte.conf.bak
sudo install -m 644 -o root -g root /tmp/nginx-projekte.conf /etc/nginx/snippets/projekte.conf
sudo nginx -t && sudo systemctl reload nginx
```

`proxy_read_timeout 65s` liegt knapp über dem Gunicorn-Timeout von
60 s. Hängt eine Anfrage, beendet Gunicorn sie zuerst und schreibt
`WORKER TIMEOUT` ins Journal. So steht die Ursache dort, wo man bei
einem `502` ohnehin zuerst sucht (5.2).

Die `location =` Blöcke sind exakte Übereinstimmungen und werden von
Nginx vor allen Prefix-Blöcken geprüft. Warum sie nötig sind, steht in
Abschnitt 7.

Die Weiterleitung von Coderr ist bewusst zweigeteilt. `rewrite` mit der
Gruppe `(.*)` hängt den Rest des Pfades an die neue Adresse an, damit
`/coderr/login.html` auf `coderr.benjaminblarr.de/login.html` landet und
nicht auf der Startseite. Der Sonderfall `/coderr` ohne Schrägstrich
passt nicht auf `location /coderr/` und braucht deshalb den eigenen
exakten Block. `permanent` entspricht `301`, Browser und Suchmaschinen
merken sich das dauerhaft.

Bei den beiden Django-Blöcken steht hinter dem Socket **kein** Pfad.
Dadurch reicht Nginx die Adresse unverändert weiter und Django sieht
`/api/contact/` und `/api/assistant/`. Der Header `X-Real-IP` ist hier
keine Kosmetik: die Ratenbegrenzung beider Endpunkte liest ihn aus, um
Absender zu unterscheiden. Ohne ihn käme jede Anfrage scheinbar von `127.0.0.1` und
das Limit würde für alle Besucher gemeinsam gelten.

Der Unterschied beim Rückfall: Join ist eine Angular-Anwendung und
braucht `/join/index.html` als Rückfall, Pokédex und El Pollo Loco sind
klassische Mehrseiten-Projekte, dort ist `=404` richtig.

### 4.6 `/etc/nginx/sites-available/benjaminblarr-dev`

Weiterleitung der alten Domain. `$request_uri` erhält den Pfad, damit
alte Links wie `benjaminblarr.dev/pokedex` auf der passenden Unterseite
landen und nicht auf der Startseite.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name benjaminblarr.dev www.benjaminblarr.dev;

    return 301 https://benjaminblarr.de$request_uri;
}
```

### 4.7 `/etc/systemd/system/assistant-embedding.service` und `assistant-laya.service`

Beide Dateien liegen im Repository unter `deploy/`, mit Kommentaren zu
den nicht offensichtlichen Zeilen. Sie sind bis auf Pfade und
Umgebungsvariablen gleich gebaut:

| Zeile | Zweck |
|---|---|
| `StartLimitIntervalSec=300`, `StartLimitBurst=5` | nach fünf Fehlstarts in fünf Minuten aufgeben, statt PyTorch endlos neu zu laden |
| `User=assistant` | eigener Benutzer ohne Zugriff auf `.env` und `/home` (3.16) |
| `Environment=HF_HUB_OFFLINE=1` | Start nur aus dem Modell-Cache: keine Abhängigkeit von Hugging Face, kein stilles Modell-Update |
| `Environment=LAYA_…` | nur Laya: `127.0.0.1`, Port 8001, nur Checkpoint `multilingual`, CPU |
| `Restart=on-failure`, `RestartSec=5` | Neustart nach Absturz oder Abschuss, nicht nach `systemctl stop` |
| `MemoryMax=3G` | Obergrenze je Dienst, damit der Kernel bei Speichermangel diesen Dienst beendet und nicht PostgreSQL |
| `MemorySwapMax=0` | lieber Neustart als ein Modell im Swap, bei dem jede Anfrage in den Timeout läuft |
| `ProtectSystem=strict` | ganzes Dateisystem schreibgeschützt, auch der eigene Modell-Cache |
| `IPAddressDeny=any`, `IPAddressAllow=localhost` | Verbindungen nur mit `127.0.0.1`, in beide Richtungen |
| übrige `Protect…`, `Restrict…`, `Private…` | Abschottung vom Kernel, von Geräten und anderen Prozessen |

Bewusst **nicht** gesetzt:

- `After=network.target`: Die Dienste reden nur über `127.0.0.1`, und
  diese Schnittstelle richtet systemd beim Hochfahren als Erstes ein.
- Eine Abhängigkeit zu `gunicorn-coderr`, in keine Richtung. Coderr
  soll weiterlaufen, wenn ein Modell-Dienst ausfällt. Django antwortet
  dann für den Assistenten mit `503`.
- `MemoryDenyWriteExecute`: oneDNN in PyTorch erzeugt zur Laufzeit
  Maschinencode, genau das verbietet die Option.

`systemd-analyze security` bewertet beide Units mit **2.7 OK**,
`gunicorn-coderr` zum Vergleich mit 9.2 UNSAFE.

Speicher, kalt gemessen am 28.09.2026 (Messverfahren in 5.7):

| Dienst | nach dem Start | Spitze |
|---|---|---|
| Embedding | 1,0 G | 1,9 G bei `build_index` |
| Laya | 2,4 G | 2,4 G, unter Last unverändert |

Beim Embedding-Dienst ist die Reserve größer. Der längste Abschnitt der
Wissensbasis hat 310 Tokens, das Modell nimmt bis 512, und der Speicher
für die Attention wächst quadratisch mit der Länge. Zusammen dürfen die
beiden Dienste 6 GB belegen, mit den 0,7 GB für den Rest bleibt der
Server unter 7,9 GB.

### 4.8 `/etc/nginx/snippets/security-headers.conf` und `security-headers-upstream.conf`

Seit dem 11.11.2026 senden alle Seiten auf diesem Server denselben Satz
Sicherheits-Header: `Strict-Transport-Security`,
`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` und
`Permissions-Policy`. Die Zeilen stehen einmal in einem Baustein und
werden von dort eingebunden, damit sie nicht in jeder Datei einzeln
gepflegt werden müssen.

Beide Dateien liegen im Repository unter `deploy/` und werden so
installiert:

```powershell
scp deploy/nginx-security-headers.conf deploy/nginx-security-headers-upstream.conf vps:/tmp/
```
```bash
sudo install -m 644 -o root -g root /tmp/nginx-security-headers.conf \
  /etc/nginx/snippets/security-headers.conf
sudo install -m 644 -o root -g root /tmp/nginx-security-headers-upstream.conf \
  /etc/nginx/snippets/security-headers-upstream.conf
sudo nginx -t
sudo systemctl reload nginx
```

**`security-headers.conf`** enthält die fünf `add_header`-Zeilen. Er
wird im `server`-Block eingebunden und zusätzlich in jedem
`location`-Block, der selbst ein `add_header` setzt (zum Beispiel für
`Cache-Control`). Der Grund ist die Vererbung in Nginx: sobald ein
`location`-Block ein eigenes `add_header` hat, gelten die geerbten aus
dem `server`-Block dort nicht mehr. Ohne die zweite Einbindung würden
genau die Antworten mit Cache-Regel ohne Sicherheits-Header
ausgeliefert.

**`security-headers-upstream.conf`** steht in den `location`-Blöcken,
die an Django weiterreichen. Django sendet vier dieser Header selbst.
Zusammen mit dem Satz von Nginx käme jeder doppelt an, bei
`X-Frame-Options` sogar mit zwei verschiedenen Werten. Der Baustein
blendet die Fassung von Django mit `proxy_hide_header` aus, übrig
bleibt die von Nginx.

In `nginx-benjaminblarr.conf` und `nginx-coderr.conf` steht seit dem
11.11.2026 auch die Sperre für versteckte Dateien
(`location ~ /\.(?!well-known) { deny all; }`). Sie verhindert, dass
Ordner wie `.git` ausgeliefert werden. `.well-known` bleibt für certbot
offen.

Die n8n-Seite (`/etc/nginx/sites-available/n8n`, Vorlage im Repository
Voice-Agent-Hotel unter `server/nginx-n8n.conf`) bindet
`security-headers.conf` ebenfalls ein. Den zweiten Baustein braucht sie
nicht, weil n8n diese Header nicht selbst sendet.

Prüfen von außen, je Seite einmal:

```bash
curl -sI https://benjaminblarr.de/ | grep -i -E "strict-transport|x-content|x-frame|referrer|permissions"
```

Erwartet sind fünf Zeilen, jede genau einmal.

---

## 5. Regelmäßiger Betrieb

### 5.1 Code-Änderung ausrollen

Seit dem 14.09.2026 automatisch. Ein Push auf `main`, also ein gemergter
Pull Request, startet in GitHub Actions den Workflow `CI/CD`. Sind `Lint`
und `Tests` grün, schickt der Job `Deploy` das Skript `deploy/deploy.sh`
per SSH an den Server. Das Skript

1. bricht ab, wenn auf dem Server versionierte Dateien geändert wurden,
2. listet geänderte Dateien, neue Migrationen, Änderungen an
   `requirements.txt` und an den Diensten des Assistenten,
3. sichert die Datenbank nach `~/backups/coderr/` (siehe 5.5),
4. setzt den Code mit `git merge --ff-only` auf genau den geprüften Commit,
5. führt `pip install`, `check`, `migrate` und `collectstatic` aus,
6. lädt Gunicorn per `HUP` neu, ohne laufende Anfragen abzubrechen,
7. baut den Wissensindex des Assistenten neu (`build_index`).

Danach prüft der Job von außen, ob `/api/base-info/` JSON und eine
statische Datei CSS liefert.

Die Schritte 5 bis 7 laufen bei jedem Deploy, auch ohne Änderung.
Scheitert ein Deploy nach dem Merge, holt **Re-run jobs** ihn deshalb
vollständig nach. Für den Index ist das der Grund, ihn jedes Mal zu
bauen und nicht nur bei Änderungen unter `knowledge/`: Ein Re-run sähe
keine Änderung mehr, und der Index bliebe ohne Meldung auf dem alten
Stand.

`build_index` steht bewusst nach dem Neuladen. Läuft der
Embedding-Dienst nicht, ist Coderr trotzdem schon ausgerollt. Der Job
wird rot, der alte Index bleibt erhalten, weil `build_index` erst alles
berechnet und dann in einer Transaktion austauscht, und ein Re-run
holt den Index nach, sobald der Dienst wieder läuft. Das kostet jeden
Deploy rund 27 Sekunden.

Die Dienste selbst kann `deploy.sh` nicht aktualisieren, dafür bräuchte
der Deploy-Schlüssel `sudo`. Steht im Log unter
`--- Changes to the assistant services ---` eine Datei, ist Handarbeit
nötig (5.7).

Nur wenn GitHub Actions nicht verfügbar ist, von Hand vom Arbeitsrechner
in **Git Bash** (PowerShell 5.1 kennt die Umleitung mit `<` nicht), im
Repository:

```bash
git fetch
ssh vps "bash -s -- $(git rev-parse origin/main)" < deploy/deploy.sh
```

Bekommt Gunicorn selbst eine neue Version, reicht `HUP` nicht. Dann
einmal von Hand:

```bash
sudo systemctl restart gunicorn-coderr
```

### 5.2 Logs ansehen

```bash
# Anwendung, live mitlesen
sudo journalctl -u gunicorn-coderr -f

# Anwendung, letzte 100 Zeilen
sudo journalctl -u gunicorn-coderr -n 100 --no-pager

# Nginx, Portfolio und Projekte
sudo tail -f /var/log/nginx/benjaminblarr.error.log
sudo tail -f /var/log/nginx/benjaminblarr.access.log

# Nginx, Coderr-Subdomain
sudo tail -f /var/log/nginx/coderr.error.log
sudo tail -f /var/log/nginx/coderr.access.log

# Datenbank
sudo journalctl -u postgresql -n 50 --no-pager

# Dienste des Assistenten, beide zusammen
sudo journalctl -u assistant-embedding -u assistant-laya -n 50 --no-pager
```

Fehler des Assistenten selbst stehen im Gunicorn-Log, jeweils mit
`Assistent:` am Anfang. Dort stehen die Laya-Werte einer abgelehnten
Frage und die Tokens einer Antwort, nie der Fragetext.

Bei einem `502 Bad Gateway` liegt die Ursache fast immer in
`journalctl -u gunicorn-coderr`, nicht im Nginx-Log.

### 5.3 Dienste

```bash
sudo systemctl restart gunicorn-coderr    # Anwendung neu starten
sudo systemctl reload nginx               # Nginx-Konfiguration neu laden
sudo nginx -t                             # Konfiguration prüfen
systemctl is-active nginx postgresql gunicorn-coderr
systemctl is-active assistant-embedding assistant-laya
sudo systemctl restart assistant-embedding assistant-laya
```

Nach einem Neustart brauchen die Dienste des Assistenten 15 bis gut 60
Sekunden, bis die Modelle geladen sind. Schnell geht es nur, wenn ihre
Dateien noch im Page Cache liegen, etwa direkt nach einem vorherigen
Start. Am 29.09.2026 brauchte Laya 62 bis 63 Sekunden, der
Embedding-Dienst 41 bis 47, am 28.09.2026 direkt nach einem Start 17 und
15. So lange antwortet der Assistent mit `503`. `systemctl status` zeigt schon vorher
`active (running)`, weil systemd nur den Prozess sieht, nicht das Modell.
Jeder Start eines der beiden Dienste startet auch
`assistant-warmup.service`, das wartet, bis die Modelle antworten, und
sie einmal rechnen lässt (5.7).

`reload` vor `restart` bevorzugen, wo möglich. `reload` unterbricht
bestehende Verbindungen nicht.

### 5.4 Demo-Daten erneuern

```bash
cd /var/www/coderr/backend
.venv/bin/python manage.py seed_demo
```

Der Befehl ist wiederholbar. Vorhandene Datensätze werden aktualisiert,
nicht doppelt angelegt. Er läuft in einer Transaktion, bei einem Fehler
bleibt der vorherige Zustand erhalten.

### 5.5 Datenbank sichern und wiederherstellen

Es gibt zwei Sicherungen, beide als gepacktes SQL aus `pg_dump`.

| | nächtlich | vor jedem Deploy |
|---|---|---|
| Auslöser | `coderr-backup.timer`, täglich 03:30 UTC | `deploy/deploy.sh`, vor dem Merge |
| Ablage | `/var/backups/coderr/db-<Datum>.sql.gz` | `~/backups/coderr/<Datum>_<Kurz-Hash>.sql.gz` |
| erstellt als | `postgres`, über `/usr/local/bin/backup-coderr.sh` | `coderr`, Passwort aus der `.env` |
| Aufbewahrung | 14 Tage | die letzten 10 |
| Media-Ordner | ja, als `media-<Datum>.tar.gz` | nein |
| Cache-Tabelle | nur die Struktur, ohne Zeilen | nur die Struktur, ohne Zeilen |

Beide lassen seit dem 29.09.2026 die Zeilen von `django_cache` aus
(`pg_dump --exclude-table-data=django_cache`). Dort stehen nur die
Zähler der Ratenbegrenzung, und ihre Schlüssel enthalten die IP-Adresse
des Besuchers. Für eine Wiederherstellung braucht es sie nicht, danach
zählen die Limits eben von vorn (Abschnitt 5.8).

Skript und Units der nächtlichen Sicherung liegen seit dem 29.09.2026
im Repository (`deploy/backup-coderr.sh`, `deploy/coderr-backup.*`).
Änderungen wie bei Nginx erst mit `diff` gegen die Server-Fassung
prüfen, dann einspielen:

```bash
diff /usr/local/bin/backup-coderr.sh /tmp/backup-coderr.sh
sudo install -m 755 -o root -g root /tmp/backup-coderr.sh /usr/local/bin/backup-coderr.sh
```

**Der Kurz-Hash im Dateinamen ist der Commit, der ausgerollt werden
sollte, nicht der, zu dem die Sicherung passt.** Die Sicherung entsteht
vor dem Merge und enthält den Stand davor. Genau diese Datei braucht man,
wenn ein Deploy mit Migration zurückgenommen werden muss.

Die nächtliche Sicherung:

```bash
# Status und naechster Lauf
systemctl list-timers coderr-backup --no-pager

# Letzte Laeufe nachlesen
sudo journalctl -u coderr-backup -n 30 --no-pager

# Sofort ausfuehren
sudo /usr/local/bin/backup-coderr.sh
```

Der Timer nutzt `Persistent=true`, ein wegen Neustart verpasster Lauf
wird also nachgeholt. `RandomizedDelaySec=300` streut den Start über
fünf Minuten.

Hostinger erstellt zusätzlich wöchentlich automatische Backups des
gesamten Servers. Ein manueller Snapshot vor riskanten Änderungen ist im
hPanel kostenlos möglich, allerdings nur einer gleichzeitig und mit
einem Tag Haltbarkeit.

#### Einspielen proben

`deploy/restore_probe.sh` spielt eine Sicherung in die Wegwerf-Datenbank
`coderr_restore_test` ein und löscht sie am Ende wieder, auch nach einem
Fehler. Dazwischen vergleicht es die Zeilenzahl jeder Tabelle mit der
echten Datenbank, prüft, ob eine ID-Sequenz hinter der höchsten ID liegt,
und fragt Django mit `migrate --plan`, ob der ausgerollte Code an der
Kopie noch etwas migrieren würde. Die echte Datenbank wird nur gelesen.
`sudo` ist nicht nötig, weil `coderr` das Recht `CREATEDB` hat
(Abschnitt 3.8).

Vom Arbeitsrechner, in PowerShell im Repository:

```powershell
scp deploy/restore_probe.sh vps:restore_probe.sh
ssh vps "bash ~/restore_probe.sh ~/backups/coderr/<datei>.sql.gz"
ssh vps "bash ~/restore_probe.sh /var/backups/coderr/<datei>.sql.gz"
ssh vps "rm ~/restore_probe.sh"
```

So wird das Ergebnis gelesen:

- **Unter `messages` steht nichts.** Das Einspielen läuft mit
  `ON_ERROR_STOP`, schon der erste Fehler bricht ab und steht dort.
- **`<- differs` ist nicht automatisch ein Fehler.** Die Live-Datenbank
  ist neuer als die Sicherung. Ein Unterschied muss sich mit dem erklären
  lassen, was seitdem passiert ist. Nach einem Deploy mit neuem Modell
  wachsen `django_migrations` um jede Migration, `django_content_type` um
  eins und `auth_permission` um vier (add, change, delete, view) pro
  Modell. Die letzten beiden legt Djangos `post_migrate` an, sie stehen in
  keiner Migrationsdatei.
- **`django_cache` weicht immer ab.** Seit dem 29.09.2026 enthalten die
  Sicherungen keine Zeilen dieser Tabelle, die Spalte `backup` zeigt
  dort `0`. Das ist gewollt.
- **Unter `Sequences` steht nichts.** Eine Sequenz unter der höchsten ID
  lässt den nächsten neuen Datensatz an einem doppelten Schlüssel
  scheitern, und das zeigt keine Zeilenzahl.
- **`No planned migration operations`.** Das gilt nur, solange seit der
  Sicherung keine Migration ausgerollt wurde.

Geprobt am 15.09.2026 mit beiden Arten: beide in einer Sekunde und ohne
Meldung eingespielt, Sequenzen in Ordnung, keine offene Migration. Die
Deploy-Sicherung vom 14.09. abends hatte eine Kontaktnachricht und einen
Cache-Eintrag weniger als die Live-Datenbank, die nächtliche vom 15.09.
stimmte in allen 17 Tabellen überein. Der Media-Ordner war nicht Teil der
Probe.

Erneut geprobt am 26.09.2026 nach dem ersten Deploy mit pgvector, wieder
mit beiden Arten. Beide enthalten `COMMENT ON EXTENSION vector` und liefen
dank Filter und `template1` ohne Meldung durch. Die Deploy-Sicherung von
vor dem Merge unterschied sich genau um das Deploy: die neue Tabelle
fehlte, `django_migrations` +2, `django_content_type` +1,
`auth_permission` +4, und `migrate --plan` nannte die beiden
`assistant_app`-Migrationen. Die direkt danach von Hand angelegte
nächtliche Sicherung (`sudo /usr/local/bin/backup-coderr.sh`) stimmte in
allen 18 Tabellen überein, ohne offene Migration.

Erneut geprobt am 29.09.2026 mit der ersten nächtlichen Sicherung ohne
Cache-Zeilen, von Hand angelegt direkt nach dem Deploy, der die
IP-Spalte der Kontaktnachrichten entfernt hat. In einer Sekunde ohne
Meldung eingespielt. Alle 18 Tabellen stimmten überein bis auf
`django_cache` (Sicherung `0`, live `3`, gewollt), keine Sequenz hinter
ihrer Tabelle, keine offene Migration. Im Dump steht die Tabelle
`django_cache`, aber kein `COPY`-Block dafür und keine Spalte
`ip_address`.

#### Notfall: Datenbank aus einer Sicherung zurückholen

Für einen Deploy, dessen Migration zurückgenommen werden muss. **Nie in
die laufende Datenbank `coderr` einspielen.** `pg_dump` schreibt reines
SQL ohne vorheriges Löschen. In eine gefüllte Datenbank eingespielt,
scheitern die Tabellen an „existiert bereits“, die Daten an doppelten
Schlüsseln, und übrig bleibt ein Mischstand.

Stattdessen entsteht die Kopie neben der echten Datenbank, und beim
Tausch bleibt die kaputte als `coderr_defekt` zum Vergleich liegen.
**Geprobt ist das Einspielen bis Schritt 3, der Tausch ab Schritt 4 noch
nicht** (Abschnitt 8).

**1. Sicherung wählen.** Die Datei, deren Kurz-Hash der gescheiterte
Commit ist:

```bash
ls -1t ~/backups/coderr/
```

**2. Zugang als `coderr` setzen.** Das Passwort kommt aus der `.env` und
erscheint nicht auf dem Bildschirm:

```bash
cd /var/www/coderr/backend
export PGHOST=localhost PGUSER=coderr
export PGPASSWORD="$(grep -m1 '^DB_PASSWORD=' .env | cut -d= -f2- | tr -d "\r\"'")"
```

**3. In eine neue Datenbank einspielen**, während Coderr noch läuft:

```bash
createdb coderr_neu
gunzip -c ~/backups/coderr/<datei>.sql.gz | grep -v '^COMMENT ON EXTENSION' \
  | psql -X -q -v ON_ERROR_STOP=1 -d coderr_neu
```

Das `grep -v` lässt die Zeile `COMMENT ON EXTENSION` weg. Sie darf nur der
Eigentümer der Extension ausführen, und das ist `postgres`, nicht `coderr`.
Ohne den Filter bricht das Einspielen an `must be owner of extension vector`
ab. `restore_probe.sh` filtert genauso.

Bricht das ab: `dropdb coderr_neu`. Die echte Datenbank ist unberührt.

**4. Anhalten und den Code zurücksetzen.** Ab hier sind Coderr und das
Kontaktformular des Portfolios offline. Der Commit vor dem Deploy steht
im Protokoll des Deploy-Jobs in der Zeile `Server:`, auf dem Server im
Reflog als Eintrag vor dem `merge`:

```bash
sudo systemctl stop gunicorn-coderr
git reflog -5
git reset --hard <commit vor dem merge>
```

**5. Die Datenbanken tauschen.** Umbenennen darf `coderr` als Besitzer
mit `CREATEDB`. Es scheitert, solange noch jemand mit der Datenbank
verbunden ist:

```bash
psql -X -d postgres -c 'ALTER DATABASE coderr RENAME TO coderr_defekt'
psql -X -d postgres -c 'ALTER DATABASE coderr_neu RENAME TO coderr'
```

**6. Prüfen und starten:**

```bash
.venv/bin/pip install -r requirements.txt
.venv/bin/python manage.py migrate --plan
.venv/bin/python manage.py collectstatic --noinput
sudo systemctl start gunicorn-coderr
```

`migrate --plan` muss `No planned migration operations` melden, bevor
Gunicorn startet. Sonst passen Code und Sicherung nicht zusammen.

**7. Danach.** `unset PGPASSWORD`. Den gescheiterten Commit auf GitHub
per Revert-PR zurücknehmen. **Den gescheiterten Deploy-Job nicht mit
Re-run jobs neu starten**, er würde denselben Commit samt Migration
wieder ausrollen. `coderr_defekt` erst mit `dropdb coderr_defekt`
löschen, wenn klar ist, dass daraus nichts mehr gebraucht wird.

**Ohne Migration** braucht es keine Sicherung und keine Ausfallzeit:

```bash
cd /var/www/coderr/backend
git reset --hard <commit vor dem merge>
.venv/bin/pip install -r requirements.txt
.venv/bin/python manage.py collectstatic --noinput
kill -HUP "$(systemctl show -p MainPID --value gunicorn-coderr)"
```

Auch dann gilt Schritt 7: Revert-PR, kein Re-run.

### 5.6 Kontaktformular

Das Formular des Portfolios postet an `/api/contact/`. Zuständig ist
die App `contact_app` im Coderr-Backend.

Ablauf einer Nachricht:

1. Angular sendet Name, E-Mail, Nachricht und das Honeypot-Feld
   `website` als JSON.
2. Ist `website` befüllt, verwirft der Server die Einsendung und
   antwortet trotzdem mit 201. Ein Bot soll nicht erkennen, dass es
   eine Falle gibt.
3. Andernfalls wird die Nachricht **zuerst in der Datenbank
   gespeichert** und erst danach versendet. Ein ausgefallener
   Mailserver kostet damit keine Anfrage.
4. Versendet wird über SMTP bei einem echten Mailanbieter, nicht vom
   Server selbst. Absender ist die eigene Adresse, die Adresse des
   Besuchers steht im `Reply-To`. Umgekehrt wäre es ein
   Fälschungsversuch und würde von Spamfiltern abgestraft.

Eingegangene Nachrichten stehen unter
`https://coderr.benjaminblarr.de/admin/` bei "Kontaktnachrichten",
inklusive der Angabe, ob der Versand geklappt hat.

Die IP-Adresse des Absenders wird seit dem 29.09.2026 nicht mehr
gespeichert, die Migration `contact_app.0002` hat die Spalte samt Inhalt
entfernt. Nach dem Speichern hatte sie keinen Zweck mehr: Die
Ratenbegrenzung läuft über den Cache, gegen Bots gibt es das
Honeypot-Feld, geantwortet wird an die E-Mail-Adresse. Soll eine
Absenderadresse doch gesperrt werden, etwa bei Spam, steht sie bis zu 15
Tage im Access-Log von Nginx. Die Uhrzeit der Nachricht (`created_at`,
UTC) mit der passenden Zeile vergleichen:

```bash
sudo grep "POST /api/contact/" /var/log/nginx/benjaminblarr.access.log
```

```bash
# Hat der Versand funktioniert?
sudo journalctl -u gunicorn-coderr -n 50 --no-pager | grep Kontaktformular

# Endpunkt direkt testen
curl -i -X POST https://benjaminblarr.de/api/contact/ \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@example.com","message":"Testnachricht."}'
```

Die Ratenbegrenzung liegt bei 5 Nachrichten pro Stunde und Absender,
eingestellt über `DEFAULT_THROTTLE_RATES` in den Django-Einstellungen.
Sie zählt über den Datenbank-Cache, damit alle Gunicorn-Prozesse
gemeinsam zählen. Nach einer Neuinstallation muss die Cache-Tabelle
einmalig angelegt werden:

```bash
.venv/bin/python manage.py createcachetable
```

### 5.7 Portfolio-Assistent

Alle Befehle in `/var/www/coderr/backend`.

#### Einschalten und ausschalten

Eingeschaltet seit dem 29.09.2026. In der `.env` `ASSISTANT_ENABLED=True`
oder `False` setzen, dann:

```bash
sudo systemctl reload gunicorn-coderr
```

`reload` genügt: Gunicorn lädt die App erst in den Workern, und die
neuen Worker lesen die `.env` beim Start neu ein. Das gilt für jede
Änderung an der `.env`, auch für einen neuen API-Schlüssel. Ohne
`reload` arbeiten die laufenden Worker mit den alten Werten weiter.

#### Die Kette prüfen, ohne einzuschalten

Schickt eine echte Frage durch Throttle, Laya, Suche, Schwelle und
Claude, aber nur in diesem einen Prozess. Von außen bleibt es bei
`503`. Kostet rund 0,3 Cent.

```bash
.venv/bin/python manage.py shell <<'EOF'
import json, time
from django.test import override_settings
from rest_framework.test import APIClient

question = {'question': 'Welche Projekte hat Benjamin mit Django gebaut?', 'lang': 'de'}
start = time.perf_counter()
with override_settings(ASSISTANT_ENABLED=True):
    response = APIClient().post('/api/assistant/', question, format='json', HTTP_HOST='benjaminblarr.de')

print(response.status_code, f'{time.perf_counter() - start:.1f} s')
print(json.dumps(response.json(), ensure_ascii=False, indent=2))
EOF
```

`HTTP_HOST` ist nötig, weil `ALLOWED_HOSTS` gesetzt ist. Am 28.09.2026:
`200` in 3,9 s, davon 3,3 s bei Claude. Ohne Kosten prüft man nur den
Schlüssel, denn das Abfragen der Modellliste kostet nichts:

```bash
.venv/bin/python manage.py shell -c "import anthropic; from django.conf import settings; print([m.id for m in anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY).models.list(limit=3)])"
```

#### Index und Messungen

```bash
.venv/bin/python manage.py build_index
.venv/bin/python manage.py evaluate_retrieval 2>&1 | grep -v "HTTP Request" | tail -n 8
.venv/bin/python manage.py evaluate_guard 2>&1 | grep -v "HTTP Request" | tail -n 4
python3 embedding_service/smoke_test.py; echo "Exit: $?"
python3 laya_service/smoke_test.py; echo "Exit: $?"
```

`build_index` läuft ohnehin bei jedem Deploy. Die Werte vom 28.09.2026
stehen in 3.16.

#### Dienste aktualisieren

Wenn das Deploy-Log unter `--- Changes to the assistant services ---`
Dateien nennt, nach dem Deploy von Hand:

```bash
embedding_service/.venv/bin/pip install -r embedding_service/requirements.txt
sudo systemctl restart assistant-embedding
```

Für Laya entsprechend mit `laya_service` und `assistant-laya`. Danach
die Smoke-Tests. Wechselt das Modell selbst, zum Beispiel ein anderes
`MODEL_NAME` im Embedding-Dienst, findet der Dienst es wegen
`HF_HUB_OFFLINE=1` nicht im Cache und startet nicht. Das neue Modell
dann erst wie in 3.16 von Hand laden. Nach einem neuen Embedding-Modell
außerdem `build_index` und `evaluate_retrieval`, weil sich alle Werte
und damit die Schwelle verschieben.

#### Unit-Dateien ändern

Hochladen und vergleichen wie bei Nginx (4.5), dann:

```bash
sudo install -m 644 -o root -g root /tmp/assistant-embedding.service /tmp/assistant-laya.service /etc/systemd/system/
systemd-analyze verify /etc/systemd/system/assistant-embedding.service /etc/systemd/system/assistant-laya.service
sudo systemctl daemon-reload
sudo systemctl restart assistant-embedding assistant-laya
```

`daemon-reload` liest die Dateien nur neu ein. Abschottung und
Speichergrenzen baut systemd beim Start eines Prozesses auf, deshalb
der `restart`. Kontrolle mit
`systemctl show -p MemoryMax -p MemorySwapMax assistant-embedding assistant-laya`
und `systemd-analyze security --no-pager | grep assistant`.

#### Speicher messen

Die Zeile `Memory:` in `systemctl status` zählt auch Dateien, die der
Dienst gelesen hat und die im Page Cache liegen. Angerechnet werden sie
dem Prozess, der sie **zuerst** gelesen hat. Hat vorher eine SSH-Sitzung
oder eine frühere Instanz des Dienstes die Modelldateien gelesen, zeigt
der Dienst zu wenig an. Für einen verlässlichen Wert, etwa vor einer
Änderung an `MemoryMax=`, kalt messen:

```bash
sudo systemctl stop assistant-embedding assistant-laya
sync; echo 1 | sudo tee /proc/sys/vm/drop_caches
sudo systemctl start assistant-embedding assistant-laya
```

Eine Minute warten, dann `build_index` und `evaluate_guard` als Last
und `systemctl status … | grep Memory` lesen. `drop_caches` leert nur
den Page Cache und ist harmlos, danach lesen alle Programme ein paar
Sekunden lang etwas langsamer. `sudo tee` statt `sudo echo … >`, weil
die Umleitung sonst von der eigenen Shell ohne Root-Rechte ausgeführt
wird.

#### Einen Absturz nachstellen

```bash
sudo kill -KILL "$(systemctl show -p MainPID --value assistant-laya)"
sleep 8
sudo journalctl -u assistant-laya -n 6 --no-pager
```

Erwartet `Failed with result 'signal'`, 5 Sekunden später
`Scheduled restart job` und eine neue PID. `systemctl kill -s KILL`
meldet unter Ubuntu 24.04 einen Fehler (Abschnitt 7).

#### Aufwärmen

Am 29.09.2026 lief die erste Frage nach dem Einschalten zweimal in das
Zeitlimit von 5 Sekunden der Django-Clients: um 15:13 bei Laya, um 15:21
beim Embedding-Dienst. Beide Dienste liefen seit dem Vortag, ein
Neustart war es also nicht. Direkt an den Diensten gemessen, nach
Stunden ohne Anfrage:

| Dienst | erste Anfrage | gleich danach |
|---|---|---|
| Laya | 10,5 s | 0,26 s |
| Embedding | 9,1 s | 0,08 s |

Wo die Zeit verloren geht, ist nicht geklärt. Innerhalb der VM kann das
Modell nicht ausgelagert werden: Die Gewichte liegen als anonymer
Speicher im Prozess (`memory.stat`: Laya `anon` 1,7 GB), und
`MemorySwapMax=0` sperrt den Swap für die Dienste. Eine naheliegende
Erklärung ist, dass der Hoster lange ungenutzten Speicher der VM
auslagert, das ist von innen nicht zu sehen.

Die Zeitlimits in Django bleiben bei 5 Sekunden, sonst reicht das
Budget bis zu Gunicorns 60 Sekunden nicht mehr (4.2). Stattdessen schickt
`deploy/assistant-warmup.sh` beiden Diensten je eine Anfrage:

- alle zehn Minuten über `assistant-warmup.timer`, zuerst zwei Minuten
  nach dem Hochfahren,
- bei jedem Start eines der beiden Dienste, ob beim Hochfahren, von Hand
  oder automatisch nach einem Absturz. Dafür steht im Service
  `WantedBy=assistant-laya.service assistant-embedding.service`.

Direkt nach einem Start lädt das Modell noch und der Port ist zu. Das
Skript fragt deshalb bis zu drei Minuten lang `/health` ab, ohne etwas
ins Journal zu schreiben, und schickt die Anfrage erst, wenn der Dienst
antwortet. Kommt ein Dienst in dieser Zeit nicht hoch, steht im Journal
`… did not come up within three minutes`. Antwortet er mit einem Fehler,
steht dort die Meldung von `curl`. In beiden Fällen scheitert der Lauf
und die Unit steht in `systemctl --failed`. So fällt ein kaputter
Dienst auch ohne Besucher auf.

Die erste Fassung wartete nur 60 Sekunden, weil 30 Wiederholungen im
Abstand von 2 Sekunden früher erschöpft waren als die eingestellte
Höchstzeit. Beim Test am 29.09.2026 brauchte Laya nach einem Neustart
aber 63 Sekunden.

Das Skript kommt mit dem normalen Deploy auf den Server und läuft direkt
aus dem Checkout. Es wird über `/bin/bash` gestartet, weil Git unter
Windows das Ausführungsrecht nicht speichert (Abschnitt 7). Die beiden
Unit-Dateien wie in 4.5 hochladen, dann:

```bash
file /tmp/assistant-warmup.service /tmp/assistant-warmup.timer
sudo install -m 644 -o root -g root /tmp/assistant-warmup.service /tmp/assistant-warmup.timer /etc/systemd/system/
systemd-analyze verify /etc/systemd/system/assistant-warmup.service /etc/systemd/system/assistant-warmup.timer
sudo systemctl daemon-reload
sudo systemctl enable assistant-warmup.service
sudo systemctl enable --now assistant-warmup.timer
```

`enable` auf den Service legt die Verweise in
`assistant-laya.service.wants/` und `assistant-embedding.service.wants/`
an, `enable --now` auf den Timer startet den Takt.

Kontrolle:

```bash
systemctl list-timers assistant-warmup --no-pager
sudo systemctl start assistant-warmup.service
sudo journalctl -u assistant-warmup -n 10 --no-pager
```

Nach einem Neustart prüfen, ob der Warm-up von selbst mitläuft. Die
Schleife wartet, solange er noch läuft (`activating`):

```bash
sudo systemctl restart assistant-laya
sleep 3
while [ "$(systemctl is-active assistant-warmup)" = activating ]; do sleep 2; done
sudo journalctl -u assistant-laya -u assistant-warmup --since "-5min" --no-pager | grep -E "Started|Uvicorn running|warmup|did not come up|curl"
```

Erwartet: `Starting assistant-warmup` in derselben Sekunde wie `Started
assistant-laya` und `Finished` kurz nach `Uvicorn running`, ohne
`curl`-Zeilen dazwischen. Am 29.09.2026 so geprüft, auch für einen
Absturz des Embedding-Dienstes per `kill -KILL`: Der Warm-up startete
schon, als der Prozess endete, wartete den automatischen Neustart ab und
war zwei Sekunden nach dem Laden fertig. Die erste echte Frage danach
kam in 5,3 Sekunden mit `200`.

Wie lange ein Lauf gedauert hat, zeigen die Zeitstempel von `Starting`
und `Finished` im Journal. In der ersten Stunde lief der Timer alle 10
bis 11 Minuten (systemd darf bis zu einer Minute später auslösen), jeder
Lauf dauerte rund eine Sekunde. Dauert ein Lauf mitten im Takt wieder
rund zehn Sekunden, war ein Modell trotz zehn Minuten kalt. Dann das
Intervall in `assistant-warmup.timer` verkürzen.

#### API-Schlüssel erneuern

1. In der Claude Console einen neuen Schlüssel anlegen.
2. In der `.env` mit `nano` austauschen, dann
   `sudo systemctl reload gunicorn-coderr`.
3. Mit der Modellliste oben prüfen.
4. Den alten Schlüssel in der Console löschen.

### 5.8 IP-Adressen

Übersicht für die Datenschutzerklärung, Stand 29.09.2026:

| Ort | wie lange | Grund |
|---|---|---|
| Access-Logs von Nginx | bis zu 15 Tage | Betrieb und Sicherheit. `logrotate` rotiert täglich und behält 14 alte Dateien (`/etc/logrotate.d/nginx`, Ubuntu-Standard) |
| `django_cache`, Ratenbegrenzung | höchstens rund 2 Stunden nach der letzten Anfrage | Kontaktformular 5 und Assistent 20 Anfragen pro Stunde und Adresse |
| Sicherungen | gar nicht | Die Cache-Tabelle wird ohne Zeilen gesichert (5.5) |
| Kontaktnachrichten | gar nicht | Spalte am 29.09.2026 entfernt (5.6) |
| Journal von Gunicorn | gar nicht | Gunicorn sieht nur den Unix-Socket und schreibt `-` statt einer Adresse |
| Anthropic | gar nicht | Die Anfrage an Claude kommt vom Server, Anthropic sieht dessen Adresse, nicht die des Besuchers. Der Fragetext geht allerdings dorthin |

Die zwei Stunden im Cache ergeben sich so: Ein Throttle schreibt seinen
Eintrag bei jeder Anfrage neu, mit einer Stunde Laufzeit. Djangos
Datenbank-Cache löscht abgelaufene Zeilen aber nur, wenn genau dieser
Schlüssel wieder gelesen wird oder die Tabelle mehr als 300 Zeilen hat.
Bei wenig Besuch bliebe also jede Adresse liegen, am 29.09.2026 lagen
dort abgelaufene Einträge vom 27.07.2026. Deshalb löscht
`manage.py clear_expired_cache` sie stündlich, nach dem Vorbild von
Djangos `clearsessions`, gestartet von `coderr-cache-cleanup.timer`.

Einrichten, Dateien aus `deploy/` wie in 4.5 hochladen:

```bash
file /tmp/coderr-cache-cleanup.service /tmp/coderr-cache-cleanup.timer
sudo install -m 644 -o root -g root /tmp/coderr-cache-cleanup.service /tmp/coderr-cache-cleanup.timer /etc/systemd/system/
systemd-analyze verify /etc/systemd/system/coderr-cache-cleanup.service /etc/systemd/system/coderr-cache-cleanup.timer
sudo systemctl daemon-reload
sudo systemctl enable --now coderr-cache-cleanup.timer
```

Nur der Timer wird aktiviert, er startet den gleichnamigen Service. Der
Service läuft als `benni`, weil der Befehl die Zugangsdaten aus der
`.env` braucht.

Kontrolle:

```bash
systemctl list-timers coderr-cache-cleanup --no-pager
sudo systemctl start coderr-cache-cleanup.service
sudo journalctl -u coderr-cache-cleanup -n 5 --no-pager
sudo -u postgres psql -d coderr -c "select count(*) as gesamt, count(*) filter (where expires < now()) as abgelaufen from django_cache"
```

Direkt nach einem Lauf muss `abgelaufen` bei `0` stehen.

---

## 6. Fehlersuche

| Symptom | Wahrscheinliche Ursache | Prüfen mit |
|---|---|---|
| `502 Bad Gateway` | Gunicorn läuft nicht oder ist abgestürzt | `sudo systemctl status gunicorn-coderr`, `journalctl -u gunicorn-coderr -n 50` |
| `400 Bad Request` | Angefragter Hostname nicht in `ALLOWED_HOSTS` | `grep ALLOWED_HOSTS .env` |
| `413 Request Entity Too Large` | `client_max_body_size` zu klein | Nginx-Konfiguration, Standard ist 1 MB |
| Admin ohne Stylesheets | `collectstatic` nicht gelaufen | `ls staticfiles/admin/css/` |
| Bilder werden nicht angezeigt | Pfad falsch zusammengesetzt | Bildadresse im Browser prüfen, muss `coderr.benjaminblarr.de/media/...` lauten, ohne `/coderr` |
| Upload schlägt fehl | Schreibrechte im `media`-Ordner | `ls -ld /var/www/coderr/backend/media` |
| `permission denied for schema public` | `GRANT ALL ON SCHEMA public` fehlt | Abschnitt 3.8 |
| CSRF-Fehler im Admin | `CSRF_TRUSTED_ORIGINS` fehlt oder falsch | `.env` prüfen, muss mit `https://` beginnen |
| SSH-Schlüssel wird ignoriert | Rechte auf `.ssh` oder `authorized_keys` zu weit | `ls -la ~/.ssh`, muss 700 und 600 sein |
| SSH-Einstellung wirkt nicht | Datei in `sshd_config.d` mit kleinerer Nummer gewinnt | `sudo sshd -T \| grep <option>` |
| Zertifikat läuft ab | certbot-Timer inaktiv | `sudo systemctl list-timers \| grep certbot` |
| Subdomain zeigt das Portfolio | `server_name` greift nicht, Anfrage landet im Standard-Block | `sudo nginx -T \| grep server_name`, Symlink in `sites-enabled` prüfen |
| Kontaktformular antwortet mit 400 | `benjaminblarr.de` aus `ALLOWED_HOSTS` entfernt | `grep ALLOWED_HOSTS .env`, Hauptdomain muss drinbleiben |
| Bildadressen enthalten `/coderr` | `FORCE_SCRIPT_NAME` noch gesetzt | `grep FORCE_SCRIPT_NAME .env`, Zeile muss weg |
| Seite lädt sehr langsam | Speicher voll, System swappt | `free -h`, `top` |
| Assistent antwortet `503` | Schalter aus, ein Dienst lädt noch oder läuft nicht, Claude nicht erreichbar oder Schlüssel ungültig | `grep ASSISTANT_ENABLED .env`, `systemctl is-active assistant-embedding assistant-laya`, `journalctl -u gunicorn-coderr` nach `Assistent:` |
| Assistent antwortet `502` | Anfrage länger als der Gunicorn-Timeout, Worker beendet | `journalctl -u gunicorn-coderr` nach `WORKER TIMEOUT`, `--timeout` mit `ps` prüfen (4.2) |
| Assistent auf der Subdomain `404` | gewollt, Zugang nur über `benjaminblarr.de` | Abschnitt 4.4 |
| Deploy rot bei `build_index` | Embedding-Dienst läuft nicht oder lädt noch | `systemctl status assistant-embedding`, dann **Re-run jobs** |
| Dienst des Assistenten startet nicht mehr | Startlimit erreicht (`start-limit-hit`), meist Modell nicht im Cache oder Rechte | Journal lesen, Ursache beheben, dann `sudo systemctl reset-failed <dienst>` und `start` |
| Dienst des Assistenten startet immer wieder neu | `MemoryMax=` erreicht, im Journal `oom-kill` | Speicher kalt messen (5.7), Grenze anpassen |
| Erste Frage nach längerer Pause `503`, im Journal `ReadTimeout` bei Laya oder Embedding | Modell kalt, Warm-up läuft nicht | `systemctl list-timers assistant-warmup`, `journalctl -u assistant-warmup` (5.7) |
| `assistant-warmup.service` in `systemctl --failed` | ein Modell-Dienst läuft nicht oder antwortet mit Fehler | `systemctl status assistant-laya assistant-embedding`, Journal beider Dienste |
| Abgelaufene Einträge in `django_cache` | Timer nicht aktiv oder Lauf gescheitert | `systemctl list-timers coderr-cache-cleanup`, `journalctl -u coderr-cache-cleanup` (5.8) |
| Restore-Probe meldet `django_cache` als abweichend | gewollt, Sicherungen enthalten keine Cache-Zeilen | Abschnitt 5.5 |

### Wichtigste Diagnosebefehle

```bash
sudo journalctl -u gunicorn-coderr -n 50 --no-pager   # Anwendungsfehler
sudo nginx -t                                          # Nginx-Syntax
sudo sshd -T                                           # wirksame SSH-Werte
.venv/bin/python manage.py check --deploy              # Produktionsreife
free -h && df -h /                                     # Speicher und Platte
```

---

## 7. Erlebte Stolpersteine

Dokumentiert, weil sie beim nächsten Projekt wieder auftreten.

**`requirements.txt` in UTF-16.** Entsteht durch
`pip freeze > requirements.txt` in der PowerShell. `pip install -r` kann
die Datei unter Linux nicht lesen. Prüfen mit `file requirements.txt`,
erwartet wird `ASCII text` oder `UTF-8`. Lösung: die Datei als UTF-8
neu schreiben. Besser gleich
`pip freeze | Out-File -Encoding utf8 requirements.txt` verwenden.

**Reihenfolge in `sshd_config.d`.** Siehe Abschnitt 3.4. Der erste Wert
gewinnt, nicht der letzte.

**Schema-Rechte ab PostgreSQL 15.** Siehe Abschnitt 3.8.

**pgvector und das Einspielen als `coderr`.** Siehe Abschnitte 3.8 und
5.5. Vor dem ersten Deploy mit pgvector lokal nachgestellt: Ohne die
Extension in `template1` scheitert jede Wiederherstellung am
`CREATE EXTENSION`, mit ihr am `COMMENT ON EXTENSION`. Aufgefallen, bevor
eine Sicherung gebraucht wurde, nicht danach.

**GitHub-Passwort funktioniert nicht.** Passwort-Anmeldung für
Git-Operationen ist seit 2021 abgeschaltet. Für private Repos wird ein
Deploy Key oder ein Personal Access Token benötigt. Bei öffentlichen
Repos ist gar keine Anmeldung nötig.

**Gastzugänge fehlten in der Datenbank.** Das Akademie-Frontend
erwartet in `config.js` die Nutzer `andrey` und `kevin` mit festgelegten
Passwörtern. Ohne diese Konten scheitert der Gast-Login-Knopf, also der
erste Klick jedes Besuchers. Die Konten werden von
`manage.py seed_demo` angelegt.

**Zeilenenden zwischen Windows und Linux.** Auf dem Arbeitsrechner ist
`core.autocrlf` aktiv, in einer Linux-Umgebung nicht. Dadurch kann
`git status` alle Dateien als geändert melden, obwohl inhaltlich nichts
geändert wurde. Konsequenz: alle Git-Operationen für dieses Repo auf
demselben System ausführen und beim Committen einzelne Dateien statt
`git add .` angeben.

**Verzeichnisrechte nach `scp`.** Nach dem Hochladen des
Angular-Builds von Windows kamen die Unterordner mit `700` auf dem
Server an. Nginx läuft als `www-data` und konnte sie nicht betreten.
Die Folge war heimtückisch: statt eines Fehlers lieferte Nginx für
jede Datei aus einem Unterordner die `index.html` aus, weil
`try_files` die Datei als nicht vorhanden ansah und auf den
SPA-Rückfall ging. Der Browser bekam also Status 200 und
`Content-Type: text/html`, wo er ein JPEG oder JSON erwartete. Bilder
blieben leer, Übersetzungen fehlten, ohne eine einzige Fehlermeldung.

Erkennungsmerkmal: `curl -sI <url> | grep content-type` liefert
`text/html` für eine Datei, die kein HTML ist.

```bash
chmod -R a+rX /var/www/portfolio
```

Das grosse `X` setzt das Ausführungsrecht nur bei Verzeichnissen. Mit
kleinem `x` würde jedes Bild als ausführbar markiert.

**Prefix-Blöcke matchen den Pfad ohne Schrägstrich nicht.** Ein
`location /join/` greift bei der Anfrage `/join` nicht, weil diese
nicht mit `/join/` beginnt. Die Anfrage fällt dann auf `location /`
durch und landet im SPA-Rückfall, liefert also das Portfolio statt des
Projekts, mit Status 200. Bei einem `root`-Verzeichnis würde Nginx
selbst auf die Variante mit Schrägstrich umleiten, bei `alias` mit
Prefix-Block nicht, weil der Block gar nicht erst zum Zug kommt.

Lösung sind die `location = /join { return 301 /join/; }` Blöcke aus
Abschnitt 4.5. Die Korrektur gehört in den Server und nicht in die
Links der eigenen Seite, denn getippte oder kopierte Adressen lassen
sich nicht kontrollieren.

**Terminal verschluckt eingefügte Zeilen.** Beim Einfügen langer
`tee`-Blöcke in die SSH-Sitzung kamen zweimal nicht alle Zeilen an. Beim
zweiten Mal rutschten sogar zwei Befehle ineinander, die Ausgabe sah
dadurch aus, als sei ein `systemctl reload` mit einem Pfad verschmolzen.
Weil die Datei danach syntaktisch trotzdem plausibel wirkte, fällt so
etwas erst beim Testen auf. Konsequenz: Konfigurationsdateien lokal
schreiben, per `scp` hochladen und mit `install` an ihren Platz legen.
Der Nebeneffekt ist erwünscht, die Dateien liegen dann versioniert auf
dem Arbeitsrechner statt nur auf dem Server.

Gegenprobe nach dem Übertragen:

```bash
wc -l /etc/nginx/sites-available/coderr
sudo nginx -t
```

**Unterpfad gegen Subdomain.** Coderr lief zuerst unter
`benjaminblarr.de/coderr/`. Das funktioniert, kostet aber an drei
Stellen Sonderbehandlung: `FORCE_SCRIPT_NAME` in Django, ein `alias`
statt `root` in Nginx und ein `proxy_pass` mit angehängtem Pfad, der den
Prefix wieder abschneidet. Jede dieser Stellen kann einzeln kaputtgehen,
und der typische Fehler ist ein doppeltes oder fehlendes `/coderr` in
Bild- und Paginierungsadressen.

Auf einer eigenen Subdomain entfallen alle drei. Die Anwendung beginnt
an der Wurzel, so wie sie es lokal auch tut. Dazu kommt die saubere
Trennung: eigenes Zertifikat, eigene Logdateien, eigene Cookie-Domain.
Der Preis ist ein zusätzlicher DNS-Eintrag.

Umgestellt wurde am 29.07.2026 auf Empfehlung des Mentors. Die alten
Adressen wurden bewusst nicht abgeschaltet, sondern leiten weiter, weil
der Link zum Zeitpunkt der Abgabe schon verschickt war.

Reihenfolge bei so einer Umstellung, damit nie eine Lücke entsteht:

1. DNS-Eintrag anlegen und Verteilung mit `dig` prüfen
2. Neuen `server`-Block anlegen und aktivieren, alter Weg bleibt bestehen
3. Zertifikat für die Subdomain holen
4. Frontend-`config.js` auf die neuen Adressen setzen
5. `FORCE_SCRIPT_NAME` aus der `.env` nehmen, Gunicorn neu starten
6. Erst jetzt die alten Blöcke durch die Weiterleitung ersetzen
7. Links im Portfolio anpassen, neu bauen, hochladen

**Abschrift der Nginx-Datei veraltet.** Vor den Änderungen für den
Assistenten zeigte ein `diff` zwischen `/etc/nginx/snippets/projekte.conf`
und `deploy/nginx-projekte.conf`, dass der Server weiter war: Cardelia
und die Cache-Regeln für Join und El Pollo Loco waren direkt auf dem
Server ergänzt worden, das Repository kannte sie nicht. Die Datei aus
dem Repository zu ändern und hochzuladen hätte diese Blöcke still
gelöscht. Konsequenz: vor jeder Änderung an einer Server-Datei erst
`diff`, bei Abweichung die Server-Fassung ins Repository holen und
getrennt committen, dann ändern. Die Abschrift in Abschnitt 4.5 ist
seitdem durch einen Verweis auf die Datei im Repository ersetzt.

**Zeilenenden neuer Dateien.** Die `.gitattributes` sorgt für LF in
allem, was Git speichert und auscheckt. Eine neu angelegte Datei liegt
aber bis dahin so auf der Platte, wie der Editor sie geschrieben hat,
unter Windows mit CRLF, und `scp` lädt genau diese Fassung hoch. systemd
hätte `User=assistant\r` gelesen, einen Benutzer mit unsichtbarem
Zeichen am Ende. Konsequenz: neue Dateien in VS Code unten rechts auf
`LF` stellen und auf dem Server mit `file` prüfen, erwartet ist
`ASCII text` ohne `with CRLF line terminators`.

**`sudo` mit `*` oder `>`.** `sudo du -sh /var/lib/assistant/…/*` fand
nichts, obwohl die Dateien da waren. Den Stern löst die eigene Shell
auf, bevor `sudo` startet, und `benni` darf den Ordner nicht lesen.
Dasselbe gilt für `sudo echo 1 > /proc/…`: Die Umleitung macht die
eigene Shell ohne Root-Rechte. Abhilfe: Befehle ohne Stern (`du -d 1`)
und `| sudo tee` statt `>`.

**Speicheranzeige zu niedrig.** Nach dem ersten Start zeigte
`systemctl status` 680 MB und 1,5 GB, kalt gemessen waren es 1,9 GB und
2,4 GB. Die Modelldateien lagen noch im Page Cache und waren der
SSH-Sitzung angerechnet, aus der die Modelle zuerst geladen worden
waren. Hätte `MemoryMax=` auf den ersten Zahlen beruht, wäre ein Dienst
nach dem nächsten Neustart des Servers an seiner Grenze gescheitert.
Messverfahren in 5.7.

**`systemctl kill -s KILL` scheitert.** Unter Ubuntu 24.04 mit systemd
255 meldet der Befehl `Failed to send signal SIGKILL to auxiliary
processes: Invalid argument`, bekannt aus anderen Projekten
([nerdctl #3147](https://github.com/containerd/nerdctl/issues/3147)).
Der Hauptprozess wurde trotzdem beendet und neu gestartet. Für Tests
`kill -KILL` mit der PID aus `systemctl show -p MainPID --value`.

**Kalte Modelle nach Leerlauf.** Nach der Einrichtung am 28.09.2026 war
die erste Anfrage nach einem Start schnell, 0,4 bis 0,8 Sekunden. Nach
Stunden ohne Anfrage dauerte sie dagegen rund 10 Sekunden, und die
erste echte Frage lief am 29.09.2026 in zwei Timeouts. Ein Test direkt
nach dem Start sagt also nichts darüber, wie sich ein Dienst nach einer
langen Pause verhält. Abhilfe ist das Aufwärmen aus 5.7. Dasselbe gilt
für die Ladezeit: 17 Sekunden bei Laya direkt nach einem vorherigen
Start, 62 bis 63 Sekunden, wenn der letzte Start länger zurücklag. Das
galt auch dann, als der Timer die laufenden Modelle warm gehalten hatte:
Beim Start werden Dateien gelesen, die der laufende Dienst nie wieder
anfasst. Die erste Fassung des Warm-ups war auf die kurze Zeit
ausgelegt und gab nach 60 Sekunden auf.

**Ausführungsrecht aus Windows.** Unter Windows setzt `chmod +x` das
Ausführungsrecht nicht in Git, alle Dateien in `deploy/` liegen dort mit
`100644`. `backup-coderr.sh` läuft trotzdem, weil `install -m 755` den
Modus auf dem Server setzt. Ein Skript, das direkt aus dem Checkout
laufen soll, wird deshalb über `bash` gestartet
(`ExecStart=/bin/bash …`), genau wie `deploy.sh` im Deploy-Job. Prüfen
mit `git ls-files -s deploy/`.

**Secret Key in der Git-Historie.** Der von `startproject` erzeugte
Schlüssel steckte im ersten Commit. Beim Öffentlichmachen eines Repos
wird die gesamte Historie lesbar, nicht nur der aktuelle Stand. Prüfen
mit `git log --all -S "django-insecure"`. In diesem Fall unkritisch, weil
es ein Entwicklungsschlüssel war und in Produktion ein anderer läuft.
Für die Zukunft: Secret Key ab dem ersten Commit in die `.env`.

---

## 8. Offene Punkte

- [ ] Das Umbenennen aus 5.5, Schritt 5, einmal proben. Das geht ohne
      Ausfallzeit an einer Kopie: einspielen, umbenennen, löschen
- [ ] Alte DNS-Einträge in der `.dev`-Zone aufräumen, seit der
      Entscheidung vom 15.09.2026 freigegeben: `A ftp` auf den alten
      Webhosting-Server, die drei `hostingermail-*._domainkey`, die
      beiden `MX`, `autodiscover`, `autoconfig` und der SPF-Eintrag.
      **Nicht anfassen:** `A @`, `AAAA @` und `CNAME www`, die zeigen
      auf den VPS und tragen die Weiterleitung bis zum Ablauf
- [ ] Ab dem 09.02.2027, nach dem Ablauf: den Nginx-Block
      `benjaminblarr-dev` (Abschnitt 4.6) samt Verweis in
      `sites-enabled` und das Zertifikat für `benjaminblarr.dev` vom
      Server entfernen. Sonst versucht certbot weiter, ein Zertifikat
      für eine Domain zu erneuern, die es nicht mehr gibt
- [ ] Den Abschnitt des Assistenten im Portfolio einhängen (Etappe 8
      im Portfolio-Repository). Der Endpunkt ist schon eingeschaltet
- [ ] Die Dauer der Warm-up-Läufe in den ersten Tagen beobachten (5.7)
      und das Intervall anpassen, falls Modelle trotzdem kalt werden
- [ ] Sicherungen von vor dem 29.09.2026 enthalten noch IP-Adressen
      (Cache und Kontaktnachrichten). Die nächtlichen laufen bis zum
      13.10.2026 von selbst heraus. Die Deploy-Sicherungen in
      `~/backups/coderr/` haben keine Zeitgrenze, die älteren von Hand
      löschen, sobald sich der Deploy vom 29.09.2026 bewährt hat
- [ ] Ablaufdatum des API-Schlüssels `coderr-server` im Kalender
      vormerken
- [ ] Deutsche Kommentare in `deploy/nginx-projekte.conf` übersetzen,
      dann hochladen wie in 4.5
- [ ] Optional: `gunicorn-coderr` genauso abschotten wie die Dienste des
      Assistenten (`systemd-analyze security`: 9.2 UNSAFE)
- [ ] Optional: `staticfiles/` in die `.gitignore`, damit `git status`
      auf dem Server ganz leer ist

### Erledigt am 29.09.2026

- [x] Abgelaufene Cache-Einträge werden stündlich gelöscht (5.8)
- [x] Beide Sicherungen ohne die Zeilen von `django_cache` (5.5)
- [x] Kontaktformular speichert keine IP-Adresse mehr (5.6)
- [x] Sicherungsskript und seine Units ins Repository geholt
- [x] Portfolio-Assistent eingeschaltet, Datenschutzerklärung des
      Portfolios um den Assistenten ergänzt
- [x] Modelle werden alle zehn Minuten und nach jedem Start aufgewärmt
      (5.7)

### Erledigt am 28.09.2026

- [x] Portfolio-Assistent eingerichtet, noch ausgeschaltet (3.16):
      Systembenutzer `assistant`, zwei abgeschottete Dienste mit
      Speichergrenze, Modelle im Cache, Index gebaut, Messwerte wie lokal
- [x] Gunicorn-Timeout 60 s, Unit-Datei ins Repository
- [x] Nginx: `/api/assistant` auf der Hauptdomain, Sperre auf der
      Subdomain, Server-Fassung von `projekte.conf` ins Repository geholt
- [x] `deploy.sh` baut den Index bei jedem Deploy neu und listet
      Änderungen an den Diensten
- [x] Eigener API-Schlüssel für den Server

### Erledigt am 26.09.2026

- [x] `postgresql-16-pgvector` 0.6.0 installiert, ohne Neustart von
      PostgreSQL. Extension als `postgres` in `coderr` und `template1`
      angelegt
- [x] Erster Deploy mit pgvector (PR #8): beide Migrationen angewendet,
      Tabelle mit HNSW-Index angelegt, `/api/assistant/` antwortet 503,
      solange `ASSISTANT_ENABLED` fehlt
- [x] Einspielen beider Sicherungsarten mit pgvector geprobt, fehlerfrei,
      siehe 5.5

### Erledigt am 15.09.2026

- [x] Einspielen beider Sicherungsarten in eine Kopie der Datenbank
      geprobt, fehlerfrei, siehe 5.5 und `deploy/restore_probe.sh`
- [x] Entschieden: `benjaminblarr.dev` wird nicht verlängert und läuft
      am 06.02.2027 aus. Alte Links aus Bewerbungen und von LinkedIn
      führen danach ins Leere, und der Name wird für jeden frei

### Erledigt am 29.07.2026

- [x] Coderr auf die eigene Subdomain `coderr.benjaminblarr.de` gelegt
- [x] Eigener Nginx-Block, eigenes Zertifikat, eigene Logdateien
- [x] `FORCE_SCRIPT_NAME` entfernt, Frontend-`config.js` angepasst
- [x] Alte Adressen unter `/coderr/` leiten dauerhaft weiter, mit
      erhaltenem Pfad
- [x] Portfolio-Link auf die neue Adresse gesetzt und neu ausgerollt
- [x] `sendMail.php` und `.htaccess` aus dem Portfolio entfernt,
      inklusive des Asset-Eintrags in `angular.json`
- [x] DNS-TTL nach der Umstellung wieder hochgesetzt
- [x] Webhosting-Tarif und ein Mail-Testabo auf auslaufend gestellt.
      Das Hosting bleibt bis 06.05.2027 erreichbar, danach ist alles
      dort Liegende weg
- [x] Darstellung des Portfolios auf allen Breiten nachgearbeitet

### Erledigt am 27.07.2026

- [x] VPS eingerichtet, abgesichert, Swap, Firewall
- [x] PostgreSQL, Django, Gunicorn, Nginx, Let's Encrypt, HSTS
- [x] Coderr live inklusive Demo-Daten und Gastzugängen
- [x] Portfolio, Join, Pokédex und El Pollo Loco umgezogen
- [x] `benjaminblarr.dev` leitet dauerhaft auf `benjaminblarr.de` um
- [x] Tägliche Sicherung von Datenbank und Medien
- [x] Kontaktformular auf eigenen Django-Endpunkt umgestellt
- [x] Coderr als viertes Projekt ins Portfolio aufgenommen
