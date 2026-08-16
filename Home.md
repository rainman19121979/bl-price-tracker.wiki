# BrickLink Price Tracker — Wiki

Willkommen im Wiki. Hier findest du **tiefere Themen** die nicht in die README passen — Tutorials mit Bildern, Formel-Rezepte für verschiedene Store-Strategien, Troubleshooting bei Problemen, und einen Contribution-Guide für Entwickler.

Der [README](https://github.com/rainman19121979/bl-price-tracker/blob/main/README.md) im Repo ist der Einstiegspunkt (was das Tool ist, Installation, Basis-Konfiguration). Das Wiki ergänzt das für Fortgeschrittenes.

## Inhalt

### Einstieg
- [**Getting-Started-Tutorial**](Getting-Started) — Schritt-für-Schritt vom Fresh-Install zum ersten Empfehlungspreis
- [**Preisformel-Rezepte**](Preisformel-Rezepte) — ~20 reale Preisformeln für verschiedene Store-Strategien (Aggressiv, Konservativ, Volumen-basiert, Cost-Guardrail, …)

### Setup + Betrieb
- [**Bare-Metal-Install**](Bare-Metal-Install) — Installation ohne Docker (Node.js + Postgres + Redis + systemd)
- [**Deployment + Security**](Deployment-Security) — VPS-Betrieb: HTTPS mit Caddy, Firewall, SSH-Härtung, Backup-Cronjob
- [**BSX-Import**](BSX-Import) — Verkäufe tracken über die 3 Import-Wege (manueller Upload, lokaler Ordner, SMB/NAS)
- [**Advanced Crawler**](Advanced-Crawler) — Wie der Crawler priorisiert, 80/20-Budget-Regel, was das Dashboard anzeigt

### Support
- [**Troubleshooting / FAQ**](Troubleshooting) — bekannte Probleme und ihre Lösungen

### Für Entwickler
- [**Contribution-Guide**](Contribution-Guide) — Repo-Struktur, häufige Contribution-Typen, Design-Entscheidungen, Git-Workflow

## Wo Fragen stellen

- **Bug oder Feature-Wunsch:** [Issues](https://github.com/rainman19121979/bl-price-tracker/issues)
- **Frage / "wie mache ich X?":** [Discussions Q&A](https://github.com/rainman19121979/bl-price-tracker/discussions/categories/q-a)
- **Idee / Vorschlag:** [Discussions Ideas](https://github.com/rainman19121979/bl-price-tracker/discussions/categories/ideas)
- **Zeig deinen Setup / dein Ergebnis:** [Discussions Show and tell](https://github.com/rainman19121979/bl-price-tracker/discussions/categories/show-and-tell)

## Für Autoren dieses Wikis

Die Wiki-Seiten sind **im Hauptrepo unter `wiki/`** versioniert (Markdown-Files). Wenn du eine Änderung machen willst, entweder direkt Datei bearbeiten und PR aufmachen, oder ein Issue eröffnen mit deiner Idee.
