# Sicher auf einem VPS betreiben

Wenn du die App auf einem VPS (Netcup, Hetzner, Contabo, Strato, DigitalOcean, …) statt daheim betreibst, ist sie **ohne extra Härtung öffentlich erreichbar**. Diese Checkliste macht das Setup produktionsreif.

Für Home-Server (Raspberry Pi im LAN, Docker auf dem eigenen PC etc.) ist die meiste Härtung unnötig — dein Router macht schon NAT und niemand von außen sieht die App.

---

## Pflicht — die Basis

### 1. Reverse Proxy mit HTTPS statt Port 3000 direkt

**Caddy** ist am einfachsten — hier ein `Caddyfile` (nur diese eine Datei, sonst nix nötig):

```
tracker.deine-domain.de {
    reverse_proxy localhost:3000
}
```

Caddy holt automatisch ein Let's-Encrypt-Zertifikat, terminiert HTTPS, leitet an die App weiter. Alternative: **nginx + certbot** (aufwändiger).

**Bequemer Weg:** der Installer hat einen "Caddy-Modus" — beim ersten Setup einfach Modus 2 statt Modus 1 wählen, dann wird Caddy mit installiert und konfiguriert.

### 2. Firewall — nur 22/80/443 offen

Auf einem Ubuntu-VPS:

```bash
ufw default deny incoming
ufw allow 22/tcp        # SSH
ufw allow 80/tcp        # HTTP (Caddy für Let's-Encrypt-Redirect)
ufw allow 443/tcp       # HTTPS
ufw enable
```

**Port 3000 NICHT direkt aufmachen** — der ist nur intern für Caddy. Postgres (5432) und Redis (6379) sowieso nicht.

### 3. In `.env` die Public-URL setzen

```bash
NEXTAUTH_URL=https://tracker.deine-domain.de
```

Sonst funktionieren Login-Cookies nicht richtig. Nach Änderung: `docker compose up -d` (Neustart des web-Containers).

### 4. Selbst-Registrierung ist per Design geschlossen

Nach dem allerersten Aufruf (bei dem du dein Admin-Konto anlegst) wird `/register` dauerhaft **404** — kein Fremder kann sich registrieren, egal ob deine URL im Netz kursiert. Die Instanz ist für **eine** Person / einen BL-Store gedacht (siehe [NOTICE.md](https://github.com/rainman19121979/bl-price-tracker/blob/main/NOTICE.md)).

Zusätzliche User anlegen: aktuell nur direkt in der DB (`psql`) oder per Prisma-Studio, ein Admin-UI dafür ist bewusst nicht dabei.

### 5. SSH-Härtung

Passwort-Login raus, nur Key-basiert:

```bash
# In /etc/ssh/sshd_config:
PasswordAuthentication no
PermitRootLogin prohibit-password
# dann: systemctl restart ssh
```

Vor dem Ändern: dein SSH-Key auf dem Server hinterlegt haben (`ssh-copy-id user@vps`), sonst schließt du dich aus.

### 6. OS-Auto-Updates

Unattended-Upgrades für's OS:

```bash
apt install unattended-upgrades
dpkg-reconfigure -plow unattended-upgrades
```

Für die App selbst: `git pull && docker compose pull && docker compose up -d` — kein Auto-Update, du entscheidest wann.

---

## Was die App selbst schon macht (musst du nicht extra tun)

- **Passwörter** mit bcrypt (cost 12) gehasht
- **BrickLink-API-Keys** AES-256-GCM verschlüsselt in DB
- **SMB-Passwörter** (falls konfiguriert) AES-256-GCM verschlüsselt
- **Session-Cookies** HTTPOnly + SameSite
- **Rate-Limits** auf Login + Registrierung + Key-Tests (Redis-backed)
- **Content-Security-Policy** Header
- **CSRF-Origin-Check** in Middleware auf POST/PUT/PATCH/DELETE
- **Middleware** blockt alle nicht-öffentlichen Routen ohne Session

---

## Was ich NICHT empfehle

- **Ohne HTTPS betreiben** — Passwörter fliegen im Klartext übers Netz
- **Port 3000 direkt exponieren** — kein CSP-Fallback, keine WAF, kein Rate-Limit auf HTTP-Ebene
- **Ohne Backups laufen lassen** — die App hat einen Backup-Download im Admin-Panel (Settings → Backup & Restore), automatisch als Cronjob:
  ```bash
  # Beispiel-Cronjob: täglich 3 Uhr, letzte 7 Tage behalten
  0 3 * * * docker exec pricetracker-db-1 pg_dump -U pricetracker pricetracker | gzip > /backups/tracker-$(date +\%F).sql.gz && find /backups -name 'tracker-*.sql.gz' -mtime +7 -delete
  ```

Wenn du das alles umsetzt, ist der VPS-Betrieb genauso sicher wie andere selbstgehostete Web-Anwendungen — nicht bank-grade, aber solide für ein Ein-Personen-Tool.

---

## Wenn du die Instanz doch für andere zugänglich machen willst

Diese App ist **für den persönlichen Selbst-Host konzipiert** — eine Person / ein BrickLink-Store pro Instanz. Wenn du sie trotzdem für andere Nutzer öffnest (Community-Instanz, Familie mit mehreren BL-Stores, kleine Nutzergruppe), musst du selbst dafür sorgen dass die **BrickLink API Terms of Use** für Publikums-Anwendungen erfüllt sind:

- **Attribution-Notice sichtbar in der UI** — der exakte Wortlaut steht in [NOTICE.md](https://github.com/rainman19121979/bl-price-tracker/blob/main/NOTICE.md): *"The term 'BrickLink' is a trademark of the LEGO Group BrickLink. This application uses the BrickLink API but is not endorsed or certified by LEGO BrickLink, Inc."*
- **Kontakt-Email prominent anzeigen** für Third-Party-Anfragen
- **Terms of Service + Privacy Policy** in visible location verlinken
- **Jeder Nutzer** muss eigener aktiver **BrickLink-Seller** sein mit eigenen API-Zugangsdaten — Preisdaten dürfen nicht zwischen fremden BL-Accounts geteilt werden
- Das **Preisdaten-Export/Import-Feature** ist ausschließlich für den eigenen Instanz-Umzug gedacht, nicht zum Teilen mit Dritten

Bei einer echten Multi-User-Öffnung übernimmst **du als Betreiber** die Verantwortung diese Klauseln in der UI umzusetzen — das Tool selbst wird bewusst nur mit dem für den Solo-Betrieb nötigen Minimum ausgeliefert.
