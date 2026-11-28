# Aufsichtsratssitzung Unternehmen 1 – TOPSIM Mastering Global Expansion

Slidev-Präsentation für die Aufsichtsratssitzung von **Unternehmen 1** im Planspiel TOPSIM *Mastering Global Expansion*
(Unternehmensführung, Prof. Dr. Martin Schreiber, FH Münster, WiSe 2026/27).

- **Termin:** 01.12.2026, 20 Minuten
- **Stand:** Periode 3
- **Gruppe:** Mathis Arends, Leon Licher, Daniel Fischer, Matteo Krandick

## Aufbau

| Inhaltsfolie | Kapitel | Inhalt |
| --- | --- | --- |
| – | | Titel, Vorstellung, Inhaltsverzeichnis |
| 1 | Ziele | Zielsystem und Messgrößen P0 → P3 |
| 2–7 | Strategien | Produktentwicklung, Europa, Nordamerika (Eintritt P2, Anpassung P3), Südamerika (Partner P3), Versorgung |
| 8–9 | Ergebnisse | Regionale Bilanz, Konzernergebnis mit Aktienkursvergleich |
| 10 | Zusammenfassung | Was gut lief, wo wir nachsteuern |
| 11 | Ausblick | Europa absichern, Südamerika verstetigen, Werk in Nordamerika? |
| Anhang | | Branchenvergleich, wertorientierte Kennzahlen, Quellen |

Das Inhaltsverzeichnis leitet zu den Zielen über. Ab den Strategien beginnt jedes Hauptkapitel mit einer Gliederungsfolie. Die Strategien gliedern sich in Produkt und Europa, Nordamerika sowie Südamerika und Versorgung. Jeder Abschnitt beginnt mit einer eigenen Einleitungsfolie.

Gliederung und Aufteilung: `docs/GLIEDERUNG.md` · Zahlen: `docs/KENNZAHLEN.md` · Aufgabe: `docs/AUFGABE.md` · Sprechertext: `VORTRAG.md`.

Die TOPSIM-Berichte liegen lokal in `quellen/` (nicht im Git).

## Nutzung

```bash
npm install
npm run dev      # Präsentation lokal starten (http://localhost:3030)
npm run build    # statischen Build nach dist/ erzeugen
npx slidev export  # PDF-Export (benötigt playwright-chromium)
```
