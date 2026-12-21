[← 2. Dateistruktur](02_dateistruktur.md) | [Inhaltsverzeichnis](README.md) | [4. Datenimport →](04_datenimport.md)

---

# 3. Vorbereitungen

Starten Sie die Anwendung `KeyGenerator.exe`.
Der Startbildschirm ist die zentrale Arbeitsfläche und wie folgt aufgebaut:

- **Oberer Bereich**: Verzeichnisauswahl und Navigationsleiste.
- **Linke Seite**: Steuerelemente für Vereins-/Gruppenauswahl, Aktionsbuttons und Einstellungen.
- **Rechte Seite**: Datentabelle zur Anzeige und Bearbeitung der Mannschaftsdaten.

Über die Radiobuttons **Vereinssicht** und **Gruppensicht** unten links wird zwischen zwei Ansichten der Datentabelle gewechselt:

- **Vereinssicht**: Zeigt alle Mannschaften eines ausgewählten Vereins gruppenübergreifend an.
- **Gruppensicht**: Zeigt alle Mannschaften einer ausgewählten Gruppe an.

Die Ansichten und ihre Tabellenspalten sind in [5. Startbildschirm](05_startbildschirm.md) im Detail beschrieben.

Die drei Hauptbuttons sind:
- **Generieren**: Startet die automatische Schlüsselzahlgenerierung (siehe [6. Schlüsselzahlen generieren](06_generierung.md)).
- **Speichern** (oder **Strg+S**): Speichert den aktuellen Stand als JSON-Datei. Falls noch kein Dateiname und Speicherort ausgewählt wurde, öffnet sich ein entsprechendes Dialogfenster.
- **Sonstiges**: Öffnet das Fenster für zusätzliche Funktionen (siehe [7. Sonstige Funktionen](07_sonstige_funktionen.md)).

> **Ansicht: Startbildschirm**
>
> Der Startbildschirm nach dem Programmstart: Links befinden sich die Datenimport-Buttons, die Referenzraster-Dropdowns, das Kontrollkästchen „Interne Duelle möglichst vorziehen bis Spielwoche:" mit der Auswahlliste der Spielwochen, die Laufzeitbegrenzung sowie die Rückgängig/Wiederherstellen-Buttons; rechts ist die noch leere Datentabelle zu sehen.
>
> ![Startbildschirm – Übersicht](../png/03-startbildschirm.png)

Bevor Sie mit dem Import oder der Eingabe von Daten beginnen können, müssen zunächst die grundlegenden Einstellungen vorgenommen werden.

## 3.1 Verzeichnis einstellen

Im oberen Bereich des Startbildschirms sehen Sie das Feld "Verzeichnis".
Hier wird der Dateipfad angezeigt, in dem die Anwendung Dateien sucht und speichert.
Standardmäßig ist das Verzeichnis auf den Speicherort der Anwendung eingestellt.

Wenn Sie ein anderes Verzeichnis verwenden möchten, klicken Sie auf den Button **Durchsuchen** rechts neben dem Textfeld.
Es öffnet sich ein Dialog, in dem Sie den gewünschten Ordner auswählen können.

## 3.2 Referenzraster einstellen

Im unteren linken Bereich des Startbildschirms befinden sich zwei Dropdown-Menüs:

- **Referenzraster für Woche A/B**: Legt die Rastergröße für die Spielwochen A und B fest.
- **Referenzraster für Woche X/Y**: Legt die Rastergröße für die Spielwochen X und Y fest.

Zur Auswahl stehen die geraden Rastergrößen von der minimalen bis zur maximalen Rastergröße der Konfiguration, in der Standardkonfiguration also **6, 8, 10, 12** und **14** (siehe [7.5 Konfiguration bearbeiten](07_sonstige_funktionen.md#75-konfiguration-bearbeiten)).
Die Voreinstellungen werden beim Programmstart automatisch aus der Konfigurationsdatei geladen: zunächst aus der mitgelieferten Standardkonfiguration (12 für A/B und 10 für X/Y), nach dem Übernehmen einer Konfiguration über **Sonstiges** → **Konfiguration bearbeiten** aus der zuletzt übernommenen Konfiguration (siehe [7.5 Konfiguration bearbeiten](07_sonstige_funktionen.md#75-konfiguration-bearbeiten)).
Diese Referenzraster bestimmen, welche Schlüsselzahlen für die jeweiligen Spielwochen auf Vereinsebene maximal vergeben werden können.

**Wichtig:** Alle drei Buttons für den Datenimport (**Manuell**, **Aus Click-TT**, **Aus Datei**) werden erst aktiviert, sobald beide Referenzraster ausgewählt sind.
Da die Standardwerte aus der Konfiguration vorbelegt werden, sind die Buttons beim Start in der Regel sofort verfügbar.

Wenn Sie die Referenzraster nachträglich ändern, werden die Schlüsselzahlen der betroffenen Spielwochen (A/B bzw. X/Y) bei allen Vereinen automatisch auf 0 zurückgesetzt – auch solche, die im neuen Bereich liegen. Denn die beiden Schlüsselzahlen eines Paars sind gegenläufig, und welche Schlüsselzahlen gegenläufig sind, hängt vom Raster ab: 10/4 ist z.B. im 12er-Raster ein gegenläufiges Paar, im 10er-Raster aber nicht. Eine Meldung nennt die betroffenen Vereine.

Die Referenzraster gehören zu den Daten, denn die Schlüsselzahlen der Vereine beziehen sich auf sie: Beim Speichern werden sie in `Data.json` mitgespeichert, und beim Laden einer Datei (**Aus Datei**) werden die dort gespeicherten Referenzraster eingestellt. Die Werte aus der Konfiguration sind nur Voreinstellungen für neue Daten und für Dateien älterer Programmversionen, die noch keine Referenzraster enthalten. Um sie zu ändern, tragen Sie unter **Sonstiges** → **Konfiguration bearbeiten** die gewünschten Referenzraster ein und klicken auf **Übernehmen** (siehe [7.5 Konfiguration bearbeiten](07_sonstige_funktionen.md#75-konfiguration-bearbeiten)).

> **Beispiel: Referenzraster**
>
> In unserem Beispiel sind die Referenzraster wie folgt eingestellt:
> - **Referenzraster A/B**: 12 – Die Erwachsenen-Gruppen spielen mit Rastergröße 12.
> - **Referenzraster X/Y**: 10 – Die Jugend- und Damen-Gruppen spielen mit Rastergröße 10.
>
> Das bedeutet: Auf Vereinsebene können für die Wochen A und B Schlüsselzahlen von 1 bis 12 vergeben werden, für die Wochen X und Y Schlüsselzahlen von 1 bis 10.

## 3.3 Begrenzung der Laufzeit

Da die Ermittlung der Schlüsselzahlen ein komplexes Optimierungsproblem darstellt, kann die maximale Laufzeit für die Generierung begrenzt werden.
Wenn die maximale Laufzeit erreicht ist, wird die beste bis dahin gefundene Lösung angezeigt.
Die Einstellung befindet sich unten links auf dem Startbildschirm:

- **Maximale Laufzeit**: Geben Sie die Laufzeit in Minuten und Sekunden ein.

Der Standardwert beträgt **2 Minuten 0 Sekunden**, was im Normalfall für eine gute Lösung ausreicht.
Sie können den Zeitraum verlängern, um eventuell eine noch bessere Lösung zu erhalten.
Wenn das Programm vor Ablauf der Zeit die optimale Lösung findet, wird die Suche automatisch vorzeitig beendet.

## 3.4 Rückgängig und Wiederherstellen

Manuelle Änderungen können sowohl in der Hauptansicht als auch im Dateninput-Fenster rückgängig gemacht und wiederhergestellt werden:

- **Strg+Z** oder Button **Rückgängig**: Letzte Änderung rückgängig machen.
- **Strg+Y** oder Button **Wiederherstellen**: Rückgängig gemachte Änderung wiederherstellen.

Dazu gehören auch die Änderungen in den Fenstern „Zusatz" (siehe [5.3 Zusätzliche Einstellungen für einzelne Teams](05_startbildschirm.md#53-zusaetzliche-einstellungen-fuer-einzelne-teams)) und „Partnerschaften" (siehe [5.4 Partnerschaften](05_startbildschirm.md#54-partnerschaften)) sowie das Ausgleichen der Heim- und Auswärtsspiele einer Gruppe über den Button **Heim/Auswärts ausgleichen** (siehe [5.2 Gruppensicht](05_startbildschirm.md#52-gruppensicht)).

Die Änderungshistorie wird beim Laden neuer Daten sowie bei der Übernahme des Ergebnisses einer Generierung automatisch zurückgesetzt; nach einer Generierung sind **Rückgängig** und **Wiederherstellen** daher deaktiviert. Das gilt auch für die Auswahl in der Konfliktauflösung, die direkt auf die Generierung folgt (siehe [6.1 Konflikte beheben](06_generierung.md#61-konflikte-beheben)); Änderungen über **Konflikte neu auflösen** können dagegen rückgängig gemacht werden. Wird eine Generierung abgebrochen, bevor eine Lösung gefunden wurde, oder schlägt sie fehl, bleibt die Historie erhalten.
Um auf den Stand vor der Generierung zurückzukehren, wird automatisch ein Backup angelegt (siehe [7.1 Backup laden](07_sonstige_funktionen.md#71-backup-laden)).

---

[← 2. Dateistruktur](02_dateistruktur.md) | [Inhaltsverzeichnis](README.md) | [4. Datenimport →](04_datenimport.md)
