# BSX-Order-Import (Verkäufe tracken)

Die `/sales`-Seite (KPI-Karten, 12-Monats-Chart, Top-10-Teile) zeigt deine eigenen Verkäufe basierend auf importierten BSX-Order-Files. **Alles andere im Tool funktioniert unabhängig davon** — wenn du die Sales-Übersicht nicht brauchst, kannst du diese Wiki-Seite komplett überspringen.

Drei Wege, wie die Orders reinkommen. Nach Setup sortiert:

---

## Weg 1: Manueller Upload (einfachster Weg)

Auf `/sales` → oben rechts **"BSX-Orders hochladen"** klicken → mehrere `.bsx`-Dateien auf einmal auswählen → fertig. Dedup ist eingebaut: dieselbe Order zweimal hochladen macht nichts kaputt.

**Ideal wenn du:**
- BrickSync auf deinem lokalen PC laufen hast und die Server-Anbindung nicht willst
- BrickSync gar nicht nutzt und BSX-Orders direkt aus BrickStore exportierst
- Nur ab und zu deinen Umsatz reinschieben willst

---

## Weg 2: Automatischer Ordner-Scan

Für den vollautomatischen Fall — BrickSync + Tracker-Server laufen im selben Netz oder auf demselben Host und du willst nix mehr manuell machen.

1. In der UI: **Einstellungen → BSX-Import → "Lokaler Ordner"** → Pfad eintragen (Admin-only)
2. Der Scheduler scannt alle 30 Minuten und liest neue Dateien
3. **Nichts wird verändert oder gelöscht** — reiner Lesezugriff

### Docker-Setup

Der Container sieht nur was du bind-mountest. Setze in `.env`:

```bash
BSX_HOST_PATH=/home/holger/bricksync/orders
```

Nach `docker compose up -d --build` erscheint der Ordner als `/bsx-orders` im Container — genau das trägst du in der UI unter "Lokaler Ordner" ein.

### Bare-Metal-Setup

Einfach den lokalen Pfad in der UI eintragen. Der Scheduler-Prozess muss Lese-Rechte auf den Ordner haben.

---

## Weg 3: SMB / NAS (netzwerkweite Freigabe)

Wenn deine BrickSync-Orders auf einem NAS liegen (Synology, QNAP, Windows-Share): **keine Docker-Config, keine Host-Vorbereitung, kein `cifs-utils` nötig**. Die App spricht SMB direkt über eine Node.js-Library.

In der UI (**Einstellungen → BSX-Import**) auf **"Netzwerkfreigabe (SMB)"** klicken und ausfüllen:

- **Host:** `nas.local` oder `192.168.1.20`
- **Share:** `lego` (der Freigabename)
- **Unterordner:** `bricksync/orders` (optional)
- **Benutzer + Passwort:** SMB-Zugangsdaten

Passwort wird AES-256 verschlüsselt in der Datenbank abgelegt (gleicher Mechanismus wie deine BrickLink-Keys).

**"Verbindung testen"** zeigt sofort ob es klappt.

---

## Was wenn was schiefgeht

Siehe [Troubleshooting → BSX-Import](./Troubleshooting.md#sonstiges). Häufigste Probleme:

- **SMB-Auth-Fehler** — meist Domain-Feld unnötig gesetzt, oder SMB1 vs SMB2/3-Konflikt zwischen NAS und App
- **"Ordner nicht gefunden"** — der Pfad ist aus Docker-Container-Sicht nicht sichtbar (bind-mount fehlt)
- **Orders werden nicht importiert** — Format-Check: `.bsx` (BrickStock XML) oder `.xml`? Die App erkennt BSX per XML-Root-Tag

---

## BrickLink-TOS-Hinweis

Die BSX-Orders enthalten Käufer-Namen, Adressen und Order-Details. Diese Daten stammen aus deinem BL-Store (nicht aus der BL-API). Behandle sie mit denselben Sorgfaltsstufen wie deine BL-Account-Daten:

- Nicht öffentlich teilen
- Kein Backup als Anhang zu Bug-Reports
- Die "Customer"-Spalte wird im Tracker aus Datenschutzgründen **nicht angezeigt** (bleibt aber in der DB als `my_sales.customer` für interne Zwecke)
