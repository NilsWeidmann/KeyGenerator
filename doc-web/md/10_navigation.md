[← 9. Fehlerbehebung](09_fehlerbehebung.md) | [Inhaltsverzeichnis](README.md) | [A. Datenmodell →](A_datenmodell.md)

---

# 10. Seitennavigation

Die folgende Übersicht zeigt alle Seiten der Web-Anwendung und wie diese von der Seitenleiste bzw. von anderen Seiten aus erreichbar sind:

- **Seitenleiste → Datenimport** → Datenimport-Seite (`/`)
  - Grundeinstellungen: Referenzraster A/B und X/Y, **Maximale Laufzeit**, **Interne Duelle möglichst vorziehen bis Spielwoche:** mit Auswahlliste der Spielwoche
  - Schritt 1: Gruppeneinteilung laden (CSV-Datei)
  - Schritt 2: Terminmeldung laden (HTML-Datei) – verfügbar nach Schritt 1
  - Schritt 3: Zwischenstand aus Datei laden (JSON-Datei) – unabhängig von Schritt 1
  - Schaltfläche **Zur Übersicht →** – verfügbar nach Schritt 1
- **Seitenleiste → Manuelle Eingabe** → Seite "Manuelle Eingabe" (`/data-entry`) – immer verfügbar; sind noch keine Daten geladen, beginnt die Seite mit einem leeren Datenbestand
  - Linke Spalte oben: Gruppentabelle
  - Linke Spalte unten: Vereinstabelle
  - Rechte Spalte: Mannschaftstabelle (Gruppen- oder Vereinsansicht) mit Schaltfläche **+ Team** in beiden Ansichten
  - Bearbeiten-Symbol bei Team → Dialog "Zusatz"
  - Schaltfläche **Speichern & zur Übersicht** → Übersicht
- **Seitenleiste → Übersicht** → Seite "Übersicht" (`/editor`) – erst nach dem Laden von Daten
  - Umschaltleiste **Gruppenansicht** / **Vereinsansicht** → Ansichtswechsel
  - Schaltfläche **Heim/Auswärts ausgleichen** (Gruppenansicht) → Heim- und Auswärtsspiele der ausgewählten Gruppe ausgleichen
  - Nach einer Generierung: Spalte **Heim/Auswärts** und Schlüsselzahl-Dropdown bei Mannschaften ohne Spielwoche
  - Bearbeiten-Symbol bei Team → Dialog "Zusatz"
  - Schaltfläche **Partner** (Vereinsansicht) → Dialog "Partnerschaften" des ausgewählten Vereins
  - Schaltfläche **Generieren** → Backup anlegen → Seite "Optimierung"
  - Dropdown **Backup laden** → Auswahl einer Sicherheitskopie (deaktiviert "Konflikte auflösen")
  - Schaltfläche **Schlüssel löschen** → Sicherheitsabfrage → alle Mannschafts- und Vereins-Schlüsselzahlen löschen
  - Schaltflächen **↶ Rückgängig** (**Strg+Z**) / **↷ Wiederherstellen** (**Strg+Y**)
  - Schaltfläche **Speichern** → Download `Data.json`
- **Optimierung** (`/solving/…`)
  - Fortschrittsbalken mit Status
  - Schaltfläche **Abbrechen** – während der Ausführung
  - Nach Abschluss ohne Konflikte → automatisch zurück zur Übersicht
  - Nach Abschluss mit Konflikten → automatisch Seite "Konflikte auflösen" (sofern jede Mannschaft eine Schlüsselzahl hat)
  - Schaltflächen **Konflikte auflösen →** und **Zurück zur Übersicht** – nach Abschluss mit Konflikten, falls nicht jede Mannschaft eine Schlüsselzahl hat
- **Seitenleiste → Konflikte auflösen** → Seite "Konflikte auflösen" (`/conflicts`) – nur nach abgeschlossener Generierung, bis ein Backup geladen oder neue Daten importiert werden; aktiviert nur, wenn jede Mannschaft eine Schlüsselzahl hat
  - Linke Spalte: Liste der Konflikte
  - Rechte Spalte: Betroffene Teams mit Schlüsselzahl-Dropdowns
  - Schaltfläche **Vorschlag** → automatischer Lösungsvorschlag
  - Schaltfläche **Anwenden & zur Übersicht** → Übersicht

Nach dem Laden von Daten bietet die Seitenleiste außerdem folgende Funktionen:

- **Seitenleiste → Ergebnisse exportieren** → Download `Results.csv` – sobald jede Mannschaft eine Schlüsselzahl hat
- **Seitenleiste → Terminmeldung exportieren** → Download `Terminmeldung.csv`
- **Seitenleiste → Konfiguration** → Seite "Konfiguration" (`/configuration`)
  - Allgemein, Altersklassen, Spielplan je Raster mit Kontrollkästchen **Doppelrunde**, Plausibilitätsprüfung
  - Schaltflächen **Importieren** (Dateiauswahl-Dialog), **Exportieren** (Download `Config.json`), **Standard laden**, **Änderungen verwerfen**, **Prüfen**, **Übernehmen**
- **Seitenleiste → CSV exportieren (historisch)** → Download `Historical.zip`
- **Seitenleiste → CSV importieren (historisch)** → Dateiauswahl-Dialog
- **Seitenleiste → Log exportieren** → Download `Log.csv` – sobald mindestens eine Generierung durchgeführt wurde
- **Seitenleiste → Entwickler-Tests** → Seite "Entwickler-Tests" (`/developer-tests`)
  - Eingabefeld **Laufzeit je Instanz (Sekunden)**
  - Schaltflächen **Generator-Tests**, **Tests aus Datei** (Dateiauswahl-Dialog) und **Abbrechen** (während eines Testlaufs)
  - Ergebnistabelle je Testinstanz

---

[← 9. Fehlerbehebung](09_fehlerbehebung.md) | [Inhaltsverzeichnis](README.md) | [A. Datenmodell →](A_datenmodell.md)
