[← 2. Dateistruktur](02_dateistruktur.md) | [Inhaltsverzeichnis](README.md) | [4. Manuelle Eingabe →](04_manuelle_eingabe.md)

---

# 3. Datenimport

Öffnen Sie die Web-Anwendung in Ihrem Browser unter der entsprechenden URL.
Die Anwendung ist wie folgt aufgebaut:

- **Linke Seite (Seitenleiste)**: Navigationsmenü mit Links zu den einzelnen Seiten sowie Export- und Importfunktionen.
- **Rechte Seite (Hauptbereich)**: Zeigt den Inhalt der aktuell geöffneten Seite.

> **Hinweis:** Beim ersten Öffnen enthält die Seitenleiste die Links **Datenimport** und **Manuelle Eingabe**. Sobald Daten geladen wurden, erscheinen zusätzlich der Link **Übersicht** sowie — unterhalb eines Trennstrichs — die Import- und Exportfunktionen. Der Link **Konflikte auflösen** erscheint erst nach dem Abschluss einer Generierung und verschwindet wieder, wenn ein Backup geladen oder ein neuer Datenimport durchgeführt wird.

> **Ansicht: Startseite der Web-Anwendung**
>
> Die Datenimport-Seite nach dem Öffnen der Anwendung: In der Seitenleiste links sind zunächst die Links "Datenimport" und "Manuelle Eingabe" sichtbar; im Hauptbereich rechts befinden sich die Schritte zum Laden von Daten sowie die Grundeinstellungen.
>
> ![Startseite der Web-Anwendung](../png/03-startbildschirm.png)

Daten können auf drei Wegen geladen werden:

1. **Import aus Click-TT** – Import aus Dateien, die aus Click-TT exportiert wurden (Schritte 1 und 2, Abschnitt [3.2](#32-import-aus-click-tt))
2. **Manuelle Eingabe** – Eingabe von Vereinen, Gruppen und Mannschaften über den gleichnamigen Link in der Seitenleiste (Abschnitt [4. Manuelle Eingabe](04_manuelle_eingabe.md)). Sie ist von Anfang an verfügbar; wurden noch keine Daten geladen, beginnt sie mit einem leeren Datenbestand.
3. **Laden aus Datei** – Laden eines zuvor gespeicherten Zwischenstands (Schritt 3, Abschnitt [3.3](#33-laden-aus-datei))

## 3.1 Grundeinstellungen

Auf der Datenimport-Seite befinden sich im Bereich **Grundeinstellungen** die folgenden Konfigurationsoptionen, die vor dem Import überprüft werden sollten.

### Referenzraster einstellen

Die Referenzrastergrößen legen fest, welche Schlüsselzahlen auf Vereinsebene maximal vergeben werden können:

- **Referenzraster für Woche A/B**: Bestimmt die Rastergröße für die Spielwochen A und B.
- **Referenzraster für Woche X/Y**: Bestimmt die Rastergröße für die Spielwochen X und Y.

Zur Auswahl stehen die geraden Rastergrößen von der minimalen bis zur maximalen Rastergröße der Konfiguration, in der Standardkonfiguration also **6, 8, 10, 12** und **14** (siehe [7.4 Konfiguration bearbeiten](07_sonstige_funktionen.md#74-konfiguration-bearbeiten)).
Wenn Sie die Referenzraster nachträglich ändern, werden die Schlüsselzahlen der betroffenen Spielwochen (A/B bzw. X/Y) bei allen Vereinen automatisch auf 0 zurückgesetzt – auch solche, die im neuen Bereich liegen. Denn die beiden Schlüsselzahlen eines Paars sind gegenläufig, und welche Schlüsselzahlen gegenläufig sind, hängt vom Raster ab: 10/4 ist z.B. im 12er-Raster ein gegenläufiges Paar, im 10er-Raster aber nicht. Ein Hinweis nennt die betroffenen Vereine.
Die Referenzraster gehören zu den Daten, denn die Schlüsselzahlen der Vereine beziehen sich auf sie: Beim Speichern werden sie in `Data.json` mitgespeichert, und beim Laden eines Zwischenstands (Schritt 3) werden die dort gespeicherten Referenzraster eingestellt. Wählen Sie die Referenzraster vor dem Laden der Gruppeneinteilung (Schritt 1), gelten sie für die neu geladenen Daten.

Die Voreinstellungen für neue Daten (standardmäßig 12 für A/B und 10 für X/Y) sind in der Konfiguration hinterlegt; sie gelten auch für Dateien älterer Programmversionen, die noch keine Referenzraster enthalten. Um sie zu ändern, tragen Sie auf der Seite **Konfiguration** (Seitenleiste) die gewünschten Referenzraster ein und klicken auf **Übernehmen** (siehe [7.4 Konfiguration bearbeiten](07_sonstige_funktionen.md#74-konfiguration-bearbeiten)).

> **Beispiel: Referenzraster**
>
> In unserem Beispiel sind die Referenzraster wie folgt eingestellt:
> - **Referenzraster A/B**: 12 – Die Erwachsenen-Gruppen spielen mit Rastergröße 12.
> - **Referenzraster X/Y**: 10 – Die Jugend- und Damen-Gruppen spielen mit Rastergröße 10.
>
> Das bedeutet: Auf Vereinsebene können für die Wochen A und B Schlüsselzahlen von 1 bis 12 vergeben werden, für die Wochen X und Y Schlüsselzahlen von 1 bis 10.

### Begrenzung der Laufzeit

Da die Ermittlung der Schlüsselzahlen ein komplexes Optimierungsproblem darstellt, wird die Generierung serverseitig ausgeführt, und ihre Laufzeit ist begrenzt:

- **Maximale Laufzeit**: Geben Sie die Laufzeit in Minuten und Sekunden ein.

Der Standardwert beträgt **2 Minuten 0 Sekunden**, was im Normalfall für eine gute Lösung ausreicht. Der Server akzeptiert höchstens 5 Minuten (300 Sekunden).
Wenn das Programm vor Ablauf der Zeit die optimale Lösung findet, wird die Suche automatisch vorzeitig beendet.
Andernfalls wird nach Ablauf der maximalen Laufzeit die beste bis dahin gefundene Lösung verwendet.

### Interne Duelle möglichst vorziehen

Das Kontrollkästchen **Interne Duelle möglichst vorziehen bis Spielwoche:** steuert, ob der Optimierungsalgorithmus versucht, Begegnungen zwischen zwei Teams desselben Vereins innerhalb derselben Gruppe in die ersten Spielwochen zu legen. Die Option ist standardmäßig aktiviert. In der Auswahlliste rechts daneben wählen Sie, bis zu welcher Spielwoche das geschehen soll (standardmäßig 3). Angeboten werden die Spielwochen 1 bis zur Anzahl der Spieltage des kleinsten Rasters, in der Standardkonfiguration also 1 bis 5. Ist das Kontrollkästchen nicht aktiviert, ist die Auswahlliste leer und gesperrt, und interne Duelle werden nicht vorgezogen; beim erneuten Aktivieren wird die zuletzt gewählte Spielwoche wieder eingestellt. Die Einstellung wird in der Konfiguration gespeichert (Wochen für interne Duelle, siehe [7.4 Konfiguration bearbeiten](07_sonstige_funktionen.md#74-konfiguration-bearbeiten)) und erscheint daher auch auf der Seite **Konfiguration**.
Die Option ist standardmäßig aktiviert; deaktivieren Sie sie, um keine entsprechende Präferenz zu verwenden. Die Einstellung bleibt erhalten, wenn Sie die Datenimport-Seite später erneut aufrufen.

## 3.2 Import aus Click-TT

Auf der Datenimport-Seite sind die Importschritte von Anfang an sichtbar.
Schritt 2 ist zunächst deaktiviert und wird erst nach Abschluss von Schritt 1 freigegeben.
Schritt 3 ist unabhängig von den anderen Schritten und kann jederzeit verwendet werden (siehe auch [3.3 Laden aus Datei](#33-laden-aus-datei)).

### Schritt 1: Gruppeneinteilung laden (CSV)

Dieser Schritt dient dem Import der Gruppen und ihrer Mannschaften.

1. Klicken Sie auf **Durchsuchen...** im ersten Schritt.
2. Wählen Sie eine CSV-Datei aus, die die Gruppeninformationen enthält (z.B. `Tabellen.csv`). Diese muss zuvor aus Click-TT heruntergeladen worden sein (Abschnitt [B.1](B_download_aus_click-tt.md#b1-gruppenstruktur-als-csv-datei-herunterladen)).
3. Nach dem Import erscheint eine grüne Bestätigung mit der Anzahl der geladenen Gruppen und Teams. Die Rastergrößen der Gruppen werden automatisch anhand der Teamanzahl ermittelt; als Minimum gilt dabei die eingestellte Referenzrastergröße für die Spielwochen A/B. Sie können anschließend manuell angepasst werden (Abschnitt [4. Manuelle Eingabe](04_manuelle_eingabe.md)).

Nach erfolgreichem Abschluss von Schritt 1 wird Schritt 2 freigeschaltet.
Außerdem erweitert sich die Seitenleiste um den Link **Übersicht** sowie die Export- und Importfunktionen.

### Schritt 2: Terminmeldung laden (HTML)

Dieser Schritt dient dem Import der Vereinsinformationen und Spielwochenwünsche.
Er ist erst verfügbar, nachdem Schritt 1 abgeschlossen wurde.

1. Klicken Sie auf **Durchsuchen...** im zweiten Schritt.
2. Wählen Sie eine HTML-Datei aus, die die Terminmeldungen enthält. Diese muss zuvor wie in den Abschnitten [B.2](B_download_aus_click-tt.md#b2-terminmeldung-als-pdf-datei-herunterladen) – [B.4](B_download_aus_click-tt.md#b4-terminmeldung-in-eine-html-datei-konvertieren) beschrieben erstellt worden sein. Wir hoffen, dass in naher Zukunft ein direkter Download der Terminmeldung in Click-TT zur Verfügung steht.
3. Nach dem Import erscheint eine grüne Bestätigung mit der Anzahl der geladenen Vereine. Spielfreiwünsche und Heim-/Auswärtswünsche werden aus der Terminmeldung nicht übernommen, da sie dort nur als Freitext-Bemerkungen stehen; tragen Sie sie bei Bedarf im Dialog „Zusatz" als **Spielfrei**, **Heimspiel** bzw. **Auswärtsspiel** ein (siehe [5.3 Zusätzliche Einstellungen für einzelne Teams](05_startbildschirm.md#53-zusaetzliche-einstellungen-fuer-einzelne-teams)).
4. Unter der Bestätigung erscheint gegebenenfalls ein gelber Kasten „Hinweise zur Terminmeldung" mit einer Liste von Auffälligkeiten; die Daten werden trotzdem übernommen:
   - Vereine und Mannschaften aus der Terminmeldung, die in der Gruppeneinteilung nicht enthalten sind, z.B. „Die Mannschaft … aus der Terminmeldung ist in der Gruppeneinteilung nicht enthalten." Sie werden nicht übernommen. Prüfen Sie, ob die richtige `Tabellen.csv` geladen wurde oder ein Verein in Click-TT anders geschrieben ist.
   - Mannschaften, die in der Terminmeldung mehrfach mit widersprüchlichen Angaben (Spielwoche oder Spieltage) vorkommen, z.B. weil eine Terminmeldung doppelt in die PDF-Datei aufgenommen wurde. Es gilt jeweils die spätere Angabe; der Hinweis nennt beide Angaben.

Hat die HTML-Datei nicht die erwartete Struktur – meist, weil sie in PDF24 nicht im Modus **Nur Text** erzeugt wurde –, erscheint eine Fehlermeldung, die auf diesen Modus hinweist. Wandeln Sie die PDF-Datei dann wie in Abschnitt [B.4](B_download_aus_click-tt.md#b4-terminmeldung-in-eine-html-datei-konvertieren) beschrieben erneut um.

Umlaute in Vereins-, Gruppen- und Mannschaftsnamen werden in Schritt 1 und 2 automatisch ersetzt (siehe [2. Dateistruktur](02_dateistruktur.md)).

Schritt 2 ist optional: Bereits nach erfolgreichem Abschluss von Schritt 1 (oder nach dem Laden einer JSON-Datei mit Gruppen in Schritt 3) wird die Schaltfläche **Zur Übersicht →** am unteren Rand der Seite aktiv; alternativ können Sie auch über den Link **Übersicht** in der Seitenleiste zur zentralen Arbeitsfläche wechseln.

## 3.3 Laden aus Datei

Wenn Sie bereits zu einem früheren Zeitpunkt einen Zwischenstand gespeichert haben, können Sie diese über den dritten Schritt ("3. Zwischenstand aus Datei laden (JSON)") wiederherstellen.
Dieser Schritt ist unabhängig von den anderen Schritten und kann auch ohne vorherigen CSV-Import verwendet werden.

1. Klicken Sie auf **Durchsuchen...** im dritten Schritt.
2. Wählen Sie eine JSON-Datei aus (z.B. `Data.json`).
3. Nach dem Laden werden alle Vereine, Gruppen und Mannschaften in der Anwendung wiederhergestellt, und die in der Datei gespeicherten Referenzraster werden eingestellt.

Umlaute in Vereins-, Gruppen- oder Mannschaftsnamen werden beim Laden ersetzt (siehe [2. Dateistruktur](02_dateistruktur.md)). Eine auf der Seite **Konfiguration** übernommene Konfiguration bleibt beim Laden einer Datei in Kraft (siehe [7.4 Konfiguration bearbeiten](07_sonstige_funktionen.md#74-konfiguration-bearbeiten)).

## 3.4 Rückgängig und Wiederherstellen

Manuelle Änderungen können sowohl auf der Seite **Übersicht** als auch auf der Seite **Manuelle Eingabe** rückgängig gemacht und wiederhergestellt werden.
Auf beiden Seiten stehen dafür folgende Schaltflächen bereit:

- **↶ Rückgängig** (oder **Strg+Z**): Letzte Änderung rückgängig machen.
- **↷ Wiederherstellen** (oder **Strg+Y**): Rückgängig gemachte Änderung wiederherstellen.

Dazu gehören auch die Änderungen in den Dialogen „Zusatz" (siehe [5.3 Zusätzliche Einstellungen für einzelne Teams](05_startbildschirm.md#53-zusaetzliche-einstellungen-fuer-einzelne-teams)) und „Partnerschaften" (siehe [5.4 Partnerschaften](05_startbildschirm.md#54-partnerschaften)), nach einer Generierung das Ändern von Schlüsselzahlen in der Übersicht sowie das Ausgleichen der Heim- und Auswärtsspiele einer Gruppe über die Schaltfläche **Heim/Auswärts ausgleichen** (siehe [5.2 Gruppenansicht](05_startbildschirm.md#52-gruppenansicht)).

Die Änderungshistorie wird beim Laden neuer Daten sowie bei der Übernahme des Ergebnisses einer Generierung automatisch zurückgesetzt. Wird eine Generierung abgebrochen, bevor eine Lösung gefunden wurde, oder schlägt sie fehl, bleibt die Historie erhalten.
Um auf den Stand vor der Generierung zurückzukehren, wird automatisch ein Backup angelegt (siehe [7.1 Backup laden](07_sonstige_funktionen.md#71-backup-laden)).

---

[← 2. Dateistruktur](02_dateistruktur.md) | [Inhaltsverzeichnis](README.md) | [4. Manuelle Eingabe →](04_manuelle_eingabe.md)
