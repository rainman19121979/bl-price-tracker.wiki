# Bare-Metal-Installation (ohne Docker)

Für Fortgeschrittene die kein Docker haben oder wollen. Der Docker-Weg ist deutlich einfacher — nutze [den Standard-Installer](https://github.com/rainman19121979/bl-price-tracker/blob/main/README.md#one-command-install-empfohlen) wenn du kannst.

**Voraussetzungen:**
- Node.js 20+
- PostgreSQL 15+ (Postgres 14 geht nicht wegen `NULLS NOT DISTINCT` in Dedup-Indizes)
- Redis 7+
- Systemd-basiertes Linux (Ubuntu/Debian/Fedora — für die Services)

---

## Grund-Setup

```bash
# Repo klonen
git clone https://github.com/rainman19121979/bl-price-tracker.git /opt/bl-price-tracker
cd /opt/bl-price-tracker

# Dependencies
npm install

# Postgres-User + -DB anlegen
sudo -u postgres createuser -P pricetracker     # Passwort setzen
sudo -u postgres createdb -O pricetracker pricetracker

# .env aus Vorlage
cp .env.example .env
# Editieren: DATABASE_URL + REDIS_URL setzen, Secrets generieren
# Am Ende der Datei die "Bare-metal only"-Zeilen aktivieren

# Migrations
npx prisma migrate deploy

# Build
npm run build
```

Danach drei Prozesse laufen lassen (in je eigenem Terminal, oder als systemd-Services siehe unten):

```bash
npm start                    # Web (Port 3000)
npm run crawler              # Crawler-Worker
npm run scheduler            # Scheduler (Cleanup + Auto-Sync + BSX-Import)
```

---

## systemd-Services (Produktion)

Damit die drei Prozesse auto-restart und boot-persistent laufen:

### `/etc/systemd/system/pricetracker-web.service`

```ini
[Unit]
Description=BrickLink Price Tracker Web
After=network.target postgresql.service redis.service

[Service]
WorkingDirectory=/opt/bl-price-tracker
ExecStart=/usr/bin/npm start
Restart=always
User=pricetracker
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

### `/etc/systemd/system/pricetracker-crawler.service`

Analog, nur `ExecStart=/usr/bin/npm run crawler`.

### `/etc/systemd/system/pricetracker-scheduler.service`

Analog, nur `ExecStart=/usr/bin/npm run scheduler`.

### Aktivieren

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pricetracker-{web,crawler,scheduler}
sudo systemctl status pricetracker-web
```

---

## Wichtig

**Nach jedem `npm run build`** (nach jeder Code-Änderung) muss der Web-Service neu gestartet werden, sonst fehlt CSS und die UI wirkt kaputt:

```bash
sudo systemctl restart pricetracker-web
```

Analog nach Dependency-Änderungen oder Prisma-Schema-Updates.

**`.env` liegt im Repo-Root** und wird beim Deployment nicht überschrieben (steht in `.gitignore`).

**Postgres-User braucht `CREATE`-Rechte** für die Migrations. Wenn du das getrennt haben willst (App-User nur `SELECT/INSERT/UPDATE/DELETE`), einen separaten Migration-User anlegen und die `npx prisma migrate deploy` mit dem laufen lassen.

---

## Update ziehen

```bash
cd /opt/bl-price-tracker
git pull
npm install                           # nur wenn package.json Änderungen
npx prisma generate                   # nur wenn schema.prisma Änderungen
npx prisma migrate deploy             # nur wenn neue Migrations
npm run build
sudo systemctl restart pricetracker-{web,crawler,scheduler}
```

Sicherer Weg (nur restart wenn Build durch ist):

```bash
npm run check && sudo systemctl restart pricetracker-web
```

---

## Prozess-Monitoring

- **Web-Logs:** `journalctl -u pricetracker-web -f`
- **Crawler-Logs:** `journalctl -u pricetracker-crawler -f`
- **Scheduler-Logs:** `journalctl -u pricetracker-scheduler -f`
- **Alle drei zusammen:** `journalctl -u 'pricetracker-*' -f`

Beim Debuggen: `grep` nach `\[Crawler\]` / `\[Scheduler\]` / `\[BSX-Import\]` — die Log-Präfixe sind konsistent.

---

## Bare-Metal vs. Docker — was ist wann besser?

**Docker (empfohlen für die meisten):**
- Ein-Kommando-Install, kein Node/Postgres/Redis-Setup nötig
- Fresh-Install auf frischem OS in ~3-5 Min
- Update-Weg trivial (`docker compose pull && up -d`)
- Container-Isolation (Postgres-Konflikt mit anderer Software auf dem Host unmöglich)

**Bare-Metal:**
- Wenn du schon einen Postgres-Server für andere Sachen hast und den mitbenutzen willst
- Wenn Docker auf deinem Host nicht funktioniert (LXC-Container mit AppArmor, restricted-Hosting-Provider)
- Wenn du Performance-Feintuning brauchst (~5-10% weniger Overhead als Docker)
- Für Contribution-Development (schneller Reload als Docker-Build-Cycle)

Sonst: Docker ist einfacher.
