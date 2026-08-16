# Crawler — Priorisierung und Budget

Der Crawler ist der Prozess der im Hintergrund kontinuierlich die BrickLink-API abfragt und deine Preisdaten frisch hält. Diese Seite erklärt wie er priorisiert, wie das API-Budget aufgeteilt wird, und wann er in welchen Modus wechselt.

**Kurzform:** der Crawler ist selbstregulierend — bei einem gesunden Setup musst du nichts konfigurieren außer der `freshDays`-Einstellung. Die Details hier sind für den Fall dass du wissen willst warum er gerade tut was er tut, oder wenn was ungewöhnlich läuft.

---

## Modi

### Full-Speed (Erst-Crawl bei leerer DB)

Wenn es Parts in deiner Watchlist gibt die noch **nie gecrawlt** wurden (`last_sold_crawl_* IS NULL`), läuft der Crawler auf voller Geschwindigkeit — er verteilt dein komplettes Tageslimit gleichmäßig über 24h.

**Beispiel:** dailyLimit=1000, externalCalls-Schätzung=288 (BrickSync) → verfügbar 712 Calls → Delay pro Call = 86400s / 712 = 121 Sek (ein Call alle 2 Min).

Dieser Modus läuft bis alle Parts einmal einen Erst-Crawl bekommen haben. Bei 10.000 Lots (× 2 Calls für sold+stock, × 6 bei SETs für C/I/S) dauert das mehrere Tage bis Wochen.

### Wartungsmodus (nach dem Erst-Crawl)

Sobald alle Parts einmal gecrawlt sind, schaltet der Crawler in den Wartungsmodus: statt maximalem Tempo verteilt er die nötigen Refreshes über `freshDays` (Default 90 Tage).

**Formel:** `(nonSetLots × 2 + setLots × 6) / freshDays = Calls pro Tag`

**Beispiel:** 10.000 non-SET-Lots + 30 SETs, freshDays=90 → (20.000 + 180) / 90 = 225 Calls/Tag → Delay 86400 / 225 = 384 Sek (ein Call alle ~6 Min).

Das ist entspannt, dein API-Budget bleibt meist frei für andere Dinge.

---

## Priorisierung (die drei Ebenen)

Wenn der Crawler den nächsten Job auswählt, geht er in dieser Reihenfolge vor:

### 1. Höchste Priorität — `changedAt` (Watchlist-Änderungen)

Wenn ein Lot per Auto-Sync als "changed" markiert wurde (Menge oder Preis in BL wurde geändert, neuer Lot angelegt), wird er sofort priorisiert.

Praktisch: du legst ein neues Teil bei BL an → nächster Auto-Sync erkennt das → `changedAt = NOW()` → der Crawler holt es beim nächsten Loop-Iteration.

### 2. Mittlere Priorität — Missstände (Country-Mismatch)

Wenn du in **Einstellungen → Verkäuferländer** einen Filter setzt (z.B. `DE`), aber die letzten Stock-Snapshots eines Lots enthalten nur `'XX'`-Zeilen (weltweit, kein Country-spezifischer Crawl), wird dieser Lot als "Missstand" markiert und priorisiert.

Der Crawler macht für ihn einen forced Stock-Job mit BL-Parameter `country_code=DE` — BL filtert Server-seitig, DB-Zeile bekommt `seller_country='DE'`, und das Detail-UI zeigt richtige DE-Angebote statt "weltweit — DE-Crawl steht noch aus".

### 3. Baseline — Freshness-Rotation

Wenn keine `changedAt`- oder Country-Mismatch-Jobs anstehen, geht der Crawler seine normale Rotation durch — der älteste Lot wird als nächstes geholt.

---

## Budget-Aufteilung: 80/20-Regel

Das API-Budget nach Maintenance ist begrenzt. Wie viel bleibt für Missstand-Priorisierung übrig?

**Formel:**
```
freeAfterMaintenance = dailyLimit - externalCalls - maintenanceCallsPerDay
boostBudget = floor(freeAfterMaintenance × 0.80)
missstandCallsPerDay = min(boostBudget, missstandCount × 2)
```

**Konkret bei einem typischen Setup:**
- dailyLimit = 1000
- externalCalls = 288 (BrickSync-Schätzung)
- maintenanceCallsPerDay = 225 (Wartungsmodus für 10k Lots)
- freeAfterMaintenance = 1000 − 288 − 225 = **487**
- boostBudget = floor(487 × 0.80) = **389** Boost-Calls/Tag

Mit 389 Boost-Calls/Tag und ~10.000 Country-Mismatch-Lots dauert die komplette Rotation ~50 Tage. Bei weniger Mismatches entsprechend schneller.

**Warum 20% Reserve?** Für unerwartete Spikes:
- Du klickst 20× "Aktualisieren" in der Detail-Seite hintereinander
- BrickSync fährt eine Batch-Order-Sync-Aktion mit 100+ Requests in kurzer Zeit
- Du triggerst die BrickStore-Extension für 500 fremde Lots die alle frisch gecrawlt werden müssen

Ohne Reserve würdest du bei diesen Spikes ans BL-Rate-Limit stoßen. Mit 20% Puffer läuft's meistens sauber durch.

---

## Wie du das Dashboard liest

### "Brauchen Update"-Karte

Priority-basierte Aufschlüsselung — jeder Lot fällt in **genau einen** Bucket (die Summe der Buckets = Total, kein Doppelzählen):

- **Neu (nie gecrawlt)** — höchste Priorität nach `changedAt`, wird als erstes abgearbeitet
- **Land-Mismatch (Stock nur weltweit)** — der Missstand-Boost-Bucket
- **Cache veraltet** — `pricingComputedAt` > 2× `freshDays` alt (selten, meist selbst-heilend)
- **Älter als N Tage** — normale Rotations-Kandidaten

### "Crawler Status"-Karte

Zeigt aktuellen Modus + Rate:
- **"Erhaltung"** — Wartungsmodus, `~X Calls/Tag`
- **"+ Y Boost für Z Missstände"** — wenn Boost aktiv ist, mit geschätzter Restzeit
- **"~X Tage"** — ETA bis alle stale-Parts abgearbeitet (bei Erst-Crawl)

---

## Wenn was nicht wie erwartet läuft

### "Crawler tut nichts"

- Kein API-Key hinterlegt → Einstellungen → BL API Keys
- `crawlerEnabled = false` in Users → Einstellungen → Crawler-Toggle
- Tageslimit erreicht → Dashboard "API Calls (24h)" ist am Limit
- Alle Parts fresh → Wartungsmodus mit langen Delays, aber macht was

Siehe [Troubleshooting → Preise/Crawler](./Troubleshooting.md#preise--crawler) für Details.

### "Neue Lots werden nicht sofort gecrawlt"

Prüfe ob der Auto-Sync `changedAt` setzt. Manuell forcieren: Watchlist-Seite → "Sync jetzt" → dann kommen neue Lots ins DB und der Crawler-Loop findet sie beim nächsten Iteration.

### "Missstände werden nicht priorisiert obwohl sichtbar"

Möglichkeiten:
- Der Boost-Budget ist 0 (dailyLimit sehr niedrig / externalCalls sehr hoch)
- Kein `sellerCountries` gesetzt → Backend hat keinen Country zum forcen
- BL-API-Rate-Limit gerade voll → Crawler wartet auf freie Slots

---

## Manuelle Eingriffe (für Notfälle)

### Einen konkreten Part sofort forcen

Detail-Seite `/parts/<partNo>/<colorId>` → oben rechts "Aktualisieren"-Button. Kostet 2 BL-Calls (bei SET: 6). Schreibt sofort in DB + recomputet den Cache.

### Alle Watchlist-Lots neu berechnen (ohne BL-Calls)

Wenn du Formel geändert hast und alle Lots frisch berechnen willst: Einstellungen speichern → das triggert automatisch `recomputeAllLotsForUser` für alle Lots.

### Crawler-State zurücksetzen

Nichts steht persistent im Crawler — er picked bei jedem Loop-Iteration frisch aus DB. Ein `systemctl restart pricetracker-crawler` (Bare-Metal) bzw. `docker compose restart crawler` (Docker) startet ihn neu, aber ändert am Verhalten nichts.

### Rolling-24h-Rate zurücksetzen

Der Crawler zählt seine BL-Calls über die letzten 24h aus `api_call_log`. Wenn du eine ungewollte Batch-Aktion gemacht hast und die Rate leeren willst, um wieder crawlen zu lassen:

```bash
docker compose exec db psql -U pricetracker -d pricetracker -c "DELETE FROM api_call_log WHERE created_at < NOW() - INTERVAL '1 hour';"
```

**Vorsicht:** damit umgehst du den TOS-konformen Rate-Limit-Tracker. BL rechnet trotzdem noch mit. Bei nächster Session-Start würde der Crawler sofort loslegen und kann ins echte BL-Limit rennen (429-Fehler).
