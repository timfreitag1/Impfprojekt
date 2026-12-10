# Impf-Erinnerung 💉

Python-Konsolenprogramm, das CSV-Exporte aus Arztpraxen einliest, prüft und daraus eine **Erinnerungsliste für Auffrischimpfungen** erzeugt.

Schulprojekt im Lernfeld 5 (Fachinformatiker/in) – Partnerarbeit, Lernsituationen 2 bis 4.

---

## Inhalt

- [Ausgangssituation](#ausgangssituation)
- [Funktionen](#funktionen)
- [Projektstruktur](#projektstruktur)
- [Voraussetzungen und Start](#voraussetzungen-und-start)
- [Datenformat](#datenformat)
- [Prüfregeln](#prüfregeln)
- [Statusberechnung](#statusberechnung)
- [Modellierung (UML)](#modellierung-uml)
- [Projektphasen](#projektphasen)
- [Rahmenbedingungen](#rahmenbedingungen)

---

## Ausgangssituation

Drei Arztpraxen (Mainz, Wiesbaden, Ingelheim) exportieren jeden Abend ihre Daten als CSV-Dateien aus dem Praxisverwaltungssystem. Eine Datenbank oder Schnittstelle gibt es noch nicht. Das Programm soll

- die Dateien einlesen und **robust prüfen** – fehlerhafte Datensätze dürfen nicht zum Absturz führen,
- die **nächsten Impftermine** je Patient und Impfstoff berechnen,
- eine **filter- und sortierbare Erinnerungsliste** ausgeben und exportieren,
- vor **zu niedrigen Impfstoffbeständen** warnen.

> Alle Daten sind fiktiv. Echte Gesundheitsdaten (Art. 9 DSGVO) werden weder im Projekt noch beim Testen verwendet.

## Funktionen

| ID  | Anforderung | Status |
|-----|-------------|:------:|
| A01 | Die drei CSV-Dateien einlesen, Anzahl gültiger Datensätze anzeigen, fehlende Dateien abfangen | ⬜ |
| A02 | Jeden Datensatz nach den Prüfregeln prüfen | ⬜ |
| A03 | Fehlerprotokoll (Datei, Zeile, Feld, Grund) führen, fehlerhafte Datensätze überspringen | ⬜ |
| A04 | Nächste Impfung und Status je Patient und Impfstoff berechnen | ⬜ |
| A05 | Erinnerungsliste nach Standort und/oder Status filtern | ⬜ |
| A06 | Nach Datum oder Name sortieren – mit **selbst programmiertem** Sortieralgorithmus | ⬜ |
| A07 | Warnung, wenn Bestand < Mindestbestand | ⬜ |
| A08 | Konsolenmenü mit `match-case` | ⬜ |
| A09 | Aktuelle Liste als CSV exportieren (Datum `TT.MM.JJJJ`) | ⬜ |

**Erweiterungen**

| ID | Erweiterung | Status |
|----|-------------|:------:|
| E1 | Zweiter, effizienterer Sortieralgorithmus (Merge Sort / Quicksort) mit Laufzeitvergleich | ⬜ |
| E2 | Neue Impfung über das Menü erfassen (Bestand sinkt um 1) | ⬜ |
| E3 | Statistik je Standort (fällig / bald fällig / ok) | ⬜ |
| E4 | Automatische Tests mit `assert` | ⬜ |

## Projektstruktur

```
Impfprojekt/
├── Daten/
│   ├── patienten.csv          # Patientenstammdaten
│   ├── impfstoffe.csv         # Impfstoffe, Intervalle, Bestände
│   └── impfungen.csv          # durchgeführte Impfungen
├── Diagramme/
│   ├── Use-Case-Diagramm.svg
│   ├── Swimlane-Diagramm.svg  # Aktivitätsdiagramm "Impfdaten importieren und prüfen"
│   ├── Klassendiagramm.svg
│   └── Notizen.md             # Mermaid-Quelltext der Diagramme
├── Projektauftrag Impf-Erinnerung.docx
├── Hilfekarten Impf-Erinnerung.docx
├── Bewertungskriterien Impf-Erinnerung.docx
├── Prozessdokumentation – Vorlage.docx
└── README.md
```

## Voraussetzungen und Start

- **Python 3.10 oder neuer** (wegen `match-case`)
- Keine Zusatzpakete – ausschließlich die Standardbibliothek (`csv`, `datetime`, `time`, …)

Das Programm muss aus dem Projektordner gestartet werden, damit der Ordner `Daten/` gefunden wird:

```bash
cd Impfprojekt
python main.py
```

> `main.py` ist ein Platzhalter – der Programmcode entsteht in Phase 3.

Beispielausgabe:

```
Geladen: 21 Patienten, 6 Impfstoffe, … Impfungen, … Fehler.
===== Impf-Erinnerung (Stichtag 01.12.2026) =====
1  Erinnerungsliste anzeigen      5  Fehlerprotokoll
2  Liste filtern                  6  Liste exportieren
3  Liste sortieren                0  Beenden
```

## Datenformat

Alle Dateien: Trennzeichen **Semikolon**, Zeichensatz **UTF-8**, erste Zeile = Spaltennamen.

**`patienten.csv`**

| Spalte | Typ | Beispiel |
|--------|-----|----------|
| `patient_id` | Text | `P001` |
| `nachname`, `vorname` | Text | `Becker`, `Lena` |
| `geburtsdatum` | Datum (`TT.MM.JJJJ`) | `28.12.1959` |
| `standort` | Text | `Wiesbaden` |

**`impfstoffe.csv`**

| Spalte | Typ | Beispiel |
|--------|-----|----------|
| `impfstoff_id` | Text | `IS02` |
| `bezeichnung` | Text | `Influenza` |
| `intervall_tage` | Ganzzahl | `365` |
| `bestand`, `mindestbestand` | Ganzzahl | `12`, `30` |

**`impfungen.csv`**

| Spalte | Typ | Beispiel |
|--------|-----|----------|
| `impfung_id` | Text | `I014` |
| `patient_id`, `impfstoff_id` | Fremdschlüssel | `P011`, `IS02` |
| `datum` | Datum (`TT.MM.JJJJ`) | `03.12.2025` |
| `charge` | Text | `HW1290` |

## Prüfregeln

| Regel | Vorgabe |
|-------|---------|
| Pflichtfelder | Kein Feld darf leer sein. |
| Datum | Format `TT.MM.JJJJ`, echtes Kalenderdatum (kein 31.02.). Impfdatum nicht nach dem Stichtag. |
| Charge | Genau zwei Großbuchstaben + vier Ziffern, z. B. `AB1234`. |
| Standort | Nur `Mainz`, `Wiesbaden` oder `Ingelheim`. |
| Zahlen | Intervall, Bestand und Mindestbestand sind ganze Zahlen ≥ 0. |
| IDs und Verweise | Jede ID ist in ihrer Datei eindeutig. Impfungen verweisen nur auf gültige Patienten und Impfstoffe. |

Die Startdaten enthalten **absichtlich fehlerhafte Datensätze**. Sie werden vom Programm erkannt und protokolliert – nicht von Hand korrigiert.

## Statusberechnung

Gerechnet wird mit dem festen **Stichtag `01.12.2026`** (Konstante im Programm). Je Patient und Impfstoff zählt nur die **letzte** Impfung.

```
nächste Impfung = letzte Impfung + intervall_tage

nächste Impfung ≤ Stichtag             → "fällig"
nächste Impfung ≤ Stichtag + 30 Tage   → "bald fällig"
sonst                                  → "ok"
```

## Modellierung (UML)

Die Diagramme liegen als SVG im Ordner [`Diagramme/`](Diagramme/), der Mermaid-Quelltext in [`Diagramme/Notizen.md`](Diagramme/Notizen.md).

### Use-Case-Diagramm
![Use-Case-Diagramm](Diagramme/Use-Case-Diagramm.svg)

### Aktivitätsdiagramm „Impfdaten importieren und prüfen“
![Swimlane-Diagramm](Diagramme/Swimlane-Diagramm.svg)

### Klassendiagramm
![Klassendiagramm](Diagramme/Klassendiagramm.svg)

## Projektphasen

| Phase | Inhalt | Meilenstein | Status |
|-------|--------|-------------|:------:|
| 1 – Modellieren (LS 2) | UML-Modellpaket, MoSCoW-Priorisierung | M1 | ✅ |
| 2 – Entwerfen (LS 3) | Pseudocode, Testfälle, Schreibtischtest, Review | M2 | ⬜ |
| 3 – Umsetzen (LS 4) | Python-Programm, technische Dokumentation, Präsentation | M3 | ⬜ |

## Rahmenbedingungen

- **Keine Datenbank** – Daten liegen ausschließlich in CSV-Dateien.
- **Keine Schnittstellen** – kein Internetzugriff, läuft vollständig lokal.
- **Nur Standardbibliothek** – keine Pakete wie `pandas`.
- **Eigener Sortieralgorithmus** – `sorted()` / `.sort()` nur zum Vergleich in E1.
- **Pair Programming** – Driver/Navigator, Wechsel spätestens alle 30 Minuten.
- **KI mit Protokoll** – jede KI-Nutzung wird in der Prozessdokumentation festgehalten.
