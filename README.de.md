# Heidi Lead Pipeline: Hausverwaltungen in Berlin

[English](README.md) · **Deutsch**

Diese Pipeline findet Berliner Hausverwaltungen, lässt einen KI-Agenten die Website jeder Firma auswerten, prüft jede Aussage des Agenten an der Quellseite und bewertet die Firmen als mögliche Kunden für einen Messdienstleister.

Entstanden für die Fallstudie *AI Agent Builder* von Heidi Systems.

| Ergebnis des vollständigen Laufs (7. November 2026) | |
|---|---|
| Gefundene Firmen in Berlin | 2.080 |
| Vom Agenten ausgewertete Websites | 1.563 |
| Aussagen, die auf der Quellseite bestätigt wurden | 96 % (3.945 / 4.127) |
| Bestätigte Ansprechpersonen | 95 % (1.601 / 1.686) |
| KI-Kosten insgesamt (Claude Haiku 5.5) | 2,93 US-Dollar (etwa 0,002 pro Firma) |

Methodik: [RULEBOOK.md](RULEBOOK.md), Kennzahlen: [KPI_LIST.md](KPI_LIST.md) (beide auf Englisch)

## So funktioniert es

Die KI übernimmt, was Urteilsvermögen braucht. Code übernimmt, was exakt sein muss. Die KI liest Websites und entnimmt Fakten, berechnet aber nie eine Bewertung.

| Schritt | Ausgeführt von | Was passiert |
|---|---|---|
| 1. Sammeln | Code | Google Places und OpenStreetMap, Berlin ist dafür in Kartenzellen aufgeteilt |
| 2. Zusammenführen | Code | Doppelte Firmen werden über Domain und Namen erkannt |
| 3. Laden | Code | Bis zu 6 Seiten pro Website, `robots.txt` wird beachtet |
| 4. Auswerten | KI | Claude liest die Seiten und gibt jeden Fakt mit Quelle und wörtlichem Zitat ab |
| 5. Prüfen | Code | Jedes Zitat wird mit dem Seitentext verglichen. Stimmt es nicht, gilt der Wert als unbekannt |
| 6. Bewerten | Code | Gewichtete Bewertung nach festen Regeln |
| 7. Exportieren | Code | Excel-Datei mit Firmen, Kennzahlen und Protokoll |

Schutzmechanismen:

- Budgetgrenze von 4 US-Dollar insgesamt und 0,05 US-Dollar pro Firma
- Qualitätsprüfung nach 25 Firmen: Bei zu vielen Fehlern oder zu hohen Kosten stoppt der Lauf von selbst
- Jede fertige Firma wird sofort gespeichert, sodass ein Neustart dort weitermacht

## Einrichten und starten

Benötigt Python 3.12 oder neuer, entwickelt unter Windows:

```powershell
py -m venv .venv
.venv\Scripts\pip install -r requirements.txt
copy .env.example .env
```

Danach `ANTHROPIC_API_KEY` und `GOOGLE_PLACES_API_KEY` in `.env` eintragen und die Pipeline starten:

```powershell
.venv\Scripts\python -m pipeline.main all
```

Alle einzelnen Befehle stehen in der [englischen Fassung](README.md#running).

## Tests

```powershell
.venv\Scripts\python -m pytest
```

247 Tests prüfen die exakten Teile: Bewertung, Zusammenführung, Zitatprüfung, Budget und den Ablauf des Agenten mit einem simulierten Modell. Wie gut die KI urteilt, wird getrennt mit von Hand geprüften Antworten gemessen.

Die Ordner `data/` und `output/` liegen absichtlich nicht im Repository, weil sie Namen und Kontaktdaten echter Personen enthalten.
