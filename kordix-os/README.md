# KORDIX OS v2.0

Persönliches KI-Betriebssystem für **Stefan Billich** — Aufbau von **Kordix AI** & **QualiPilot** als führende KI-gestützte GMP-, CSV- und Compliance-Plattform.

---

## Was ist das?

Eine strukturierte, wiederverwendbare Arbeitsumgebung, die KI-Agenten, Workflows, Templates und Wissen für vier Geschäftsbereiche bündelt:

1. **QualiPilot** — KI-basierte CSV-Plattform (URS · FRS · DS · TM · RA · IQ/OQ/PQ · Part 11 · Annex 11 · Audit Trail · AI Validation · Gap/Supplier Assessment)
2. **GMP Digital Products** — verkaufbare PDF-Guides, Checklisten, Templates, Validation Kits (Etsy · Gumroad · Shopify)
3. **Kordix AI** — die Marke: CSV-Beratung, KI-Beratung, Prompt Engineering, digitale Produkte
4. **Content Factory** — YouTube · TikTok · Instagram · LinkedIn

---

## Ordnerstruktur

| Ordner | Zweck |
|---|---|
| `00_Dashboard/` | Single source of truth: Projekte, Finanzen, Roadmap, Backlog, Ideen |
| `01_Projects/` | Ein Unterordner pro Geschäftsbereich |
| `02_Agents/` | Agenten-Definitionen (Rolle, Auftrag, Output) |
| `03_Workflows/` | Mehrstufige Agenten-Ketten (z. B. CSV → Risk → Part 11 → Writer → Review) |
| `04_Templates/` | Wiederverwendbare Vorlagen (URS, FMEA, Audit-Checklisten …) |
| `05_Knowledge/` | Regulatorisches Wissen (GAMP 5, Annex 11, 21 CFR Part 11, ICH Q9) |
| `06_Outputs/` | Generierte Artefakte (Drafts, fertige Produkte) |
| `07_Prompts/` | Wiederverwendbare Prompt-Bausteine |
| `08_Automations/` | Automatisierungs-Specs (n8n, Zapier, Skripte) |
| `09_Archive/` | Abgeschlossenes / Veraltetes |

---

## Befehle (an die KI)

| Befehl | Was passiert |
|---|---|
| `KORDIX START` | Dashboard lesen → aktive Projekte → Status → Blocker → Top-3-Aufgaben → Dateien → Wochenplan |
| `KORDIX DAILY` | Wichtigste Aufgabe · schnellster Umsatzhebel · Content-Idee · Produktidee · QualiPilot-Fortschritt · nächster Meilenstein |
| `KORDIX PRODUCT` | Produktname · Zielgruppe · Pain Point · PDF-Struktur · Spreadsheet · Verkaufsseite · Mockups · Preis · Upsells · Bundle |
| `KORDIX VIDEO` | Hook · Script · Voiceover · Storyboard · Higgsfield/Kling Prompt · Thumbnail · SEO · CTA |
| `KORDIX CSV` | CSV Assessment · GAMP-Kategorie · ICH Q9 Risiko · Part 11 · Annex 11 · Validation Plan · URS · TM · IQ/OQ/PQ |

Details siehe [`COMMANDS.md`](COMMANDS.md).

---

## Priorisierungs-Raster (jede Aufgabe bewerten)

Umsatzpotential · Aufwand · Automatisierung · Skalierbarkeit · Kordix-Synergie — je ★ (1–5).

---

> Hinweis: Diese Struktur wurde außerhalb des `notebooklm-py`-Repos angelegt und ist eigenständig.
