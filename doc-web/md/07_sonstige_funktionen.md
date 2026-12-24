[← 6. Schlüsselzahlen generieren](06_generierung.md) | [Inhaltsverzeichnis](README.md) | [8. Typischer Arbeitsablauf →](08_arbeitsablauf.md)

---

# 7. Sonstige Funktionen

Sobald Daten geladen sind, stehen in der **Seitenleiste** folgende Funktionen zur Verfügung:

| Funktion | Beschreibung |
|----------|--------------|
| Ergebnisse exportieren | Exportiert die generierten Schlüsselzahlen als CSV-Datei mit Gruppen, Mannschaften, Schlüsselzahlen, Wunsch-Schlüsselzahlen, Spielwochen und Zusatz-Vorgaben. Falls die zugewiesene Schlüsselzahl nicht in der Wunschliste enthalten ist (Konflikt), wird dies in der Spalte "Wunsch" sichtbar. Nur verfügbar, wenn jede Mannschaft eine Schlüsselzahl hat. |
| Terminmeldung exportieren | Exportiert eine CSV-Datei mit Spieltag (Wochentag + Uhrzeit) und Ersatzspieltag je Mannschaft. Nützlich, um die Vollständigkeit der Terminmeldung zu überprüfen. |
| Konfiguration | Öffnet die Seite **Konfiguration**, auf der die Konfiguration (Spielpläne, Voreinstellungen der Referenzraster, Rastergrößen, Altersklassen, interne Spielwochen, max. Abweichung, Doppelrunden) bearbeitet, auf Plausibilität geprüft, importiert und exportiert werden kann. Siehe Abschnitt 7.4. |
| CSV exportieren (historisch) | Exportiert die Daten in ein älteres CSV-Format. |
| CSV importieren (historisch) | Importiert Daten aus einem älteren CSV-Format. |
| Log exportieren | Lädt das Protokoll der Generierungsläufe der aktuellen Sitzung als `Log.csv` herunter. Siehe Abschnitt 7.6. |
| Entwickler-Tests | Öffnet die Seite **Entwickler-Tests** mit automatisierten Tests des Generierungsalgorithmus (für die normale Anwendung nicht notwendig). Siehe Abschnitt 7.7. |

## 7.1 Backup laden

Vor jeder Generierung wird automatisch eine Sicherheitskopie des aktuellen Datenstands im Browser-Speicher erstellt.
Falls Sie nach der Generierung einen Fehler bemerken, können Sie den vorherigen Zustand auf der **Übersicht** wiederherstellen:

1. Klicken Sie in der Übersicht auf das Dropdown-Menü **Backup laden**.
2. Wählen Sie die gewünschte Sicherheitskopie anhand des Zeitstempels aus.
3. Der geladene Zustand wird sofort wiederhergestellt.

Das Laden eines Backups blendet außerdem den Link **Konflikte auflösen** in der Seitenleiste aus (siehe [6.2 Konflikte auflösen](06_generierung.md#62-konflikte-aufloesen)). Eine auf der Seite **Konfiguration** übernommene Konfiguration bleibt dabei in Kraft (siehe [7.4 Konfiguration bearbeiten](#74-konfiguration-bearbeiten)).

> **Ansicht: Dropdown-Menü „Backup laden"**
>
> Das Dropdown-Menü "Backup laden" in der Übersicht nach einer Generierung: Es zeigt die verfügbaren Sicherheitskopien mit Zeitstempel an.
>
> ![Dropdown-Menü „Backup laden"](../png/07-zusatzfunktionen.png)

**Hinweis:** Sicherheitskopien werden nur im Speicher dieses Browsers abgelegt und bleiben auch nach dem Neuladen der Seite erhalten. Ist der Speicher voll, werden die ältesten Sicherheitskopien zuerst entfernt. Beim Löschen der Browserdaten gehen sie verloren. Um den aktuellen Stand dauerhaft zu sichern, laden Sie die Daten regelmäßig über den Button **Speichern** als `Data.json` herunter.

## 7.2 Ergebnisse exportieren

Nach der Generierung können Sie die Ergebnisse als CSV-Datei herunterladen, um diese in einer übersichtlichen Form anzusehen (z.B. mit Microsoft Excel) und anschließend in Click-TT zu übertragen:

1. Klicken Sie in der Seitenleiste auf **Ergebnisse exportieren**.
2. Die Datei wird direkt in den Browser-Downloads-Ordner heruntergeladen.

Der Eintrag **Ergebnisse exportieren** ist erst aktiviert, wenn jede Mannschaft eine Schlüsselzahl hat.

In der exportierten CSV-Datei beginnt jede Gruppe mit einer Kopfzeile (Gruppenname und Rastergröße). Darauf folgt je Mannschaft eine Zeile mit den Spalten `Gruppe/Team;Schluessel;Wunsch;Spielwoche;Zusatz-Vorgaben`, also Mannschaftsname, zugewiesene Schlüsselzahl, Wunsch-Schlüsselzahlen, Spielwoche sowie Zusatzvorgaben je Spieltag. Die Spalte „Zusatz-Vorgaben" ist nur bei Mannschaften gefüllt, die an mindestens einem Spieltag eine Heimspiel-, Auswärtsspiel- oder Spielfrei-Vorgabe haben.
Falls die zugewiesene Schlüsselzahl nicht in der Wunschliste enthalten ist (Konflikt), wird dies in der Spalte "Wunsch" kenntlich gemacht.

## 7.3 Terminmeldung exportieren

Mit dieser Funktion können Sie die eingegebenen Terminmeldungen zur Überprüfung exportieren:

1. Klicken Sie in der Seitenleiste auf **Terminmeldung exportieren**.
2. Die Datei wird direkt in den Browser-Downloads-Ordner heruntergeladen.

Die erzeugte CSV-Datei enthält je Mannschaft den gemeldeten Spieltag (Wochentag und Uhrzeit) sowie den Ersatzspieltag.
Sie eignet sich dazu, die Vollständigkeit der Terminmeldung zu überprüfen.
Mit der Schlüsselzahlen-Generierung im engeren Sinne hat diese Zusatzfunktion nichts zu tun.

## 7.4 Konfiguration bearbeiten

Die Konfiguration legt fest, welche Spielpläne (Heim-/Auswärtsspieltage je Raster), Voreinstellungen der Referenzraster für neue Daten, minimale und maximale Rastergrößen sowie Altersklassen unterstützt werden. Sie enthält außerdem die Anzahl der Spielwochen, in denen interne Begegnungen bevorzugt werden sollen (`internalWeeks`, Standard: 3), sowie die maximale Anzahl an Spieltagen, an denen sich die Heim-/Auswärtsfolgen zweier Schlüsselzahlen unterscheiden dürfen, damit diese noch als „ähnlich" gelten (`maxDeviation`, Standard: 2). Schließlich legt sie fest, welche Rastergrößen als Doppelrunde (mit Hin- und Rückrunde) gespielt werden (`doubleRound`, Standard: Rastergröße 6, siehe unten).
Sie kann in der Anwendung bearbeitet, als Datei gespeichert und auf einem anderen Rechner oder in einer anderen Saison wiederverwendet werden.

**Konfiguration bearbeiten:**
1. Klicken Sie in der Seitenleiste auf **Konfiguration** (verfügbar, sobald Daten geladen sind). Es öffnet sich die Seite **Konfiguration** mit der aktuell gültigen Konfiguration. Als Voreinstellung der Referenzraster zeigt sie die aktuell eingestellten Referenzraster. Unter **Plausibilitätsprüfung** steht sofort das Prüfergebnis dieser Konfiguration.
2. Passen Sie die Einstellungen an:
   - **Allgemein**: Min. Rastergröße, Max. Rastergröße, Referenzraster Woche A/B und Woche X/Y (Voreinstellung für neue Daten), Wochen für interne Duelle und Max. Abweichung (ähnlich). Rastergrößen werden aus Auswahllisten gewählt, die nur gerade Werte anbieten: die minimale und maximale Rastergröße von 2 bis 40, die Referenzraster von der minimalen bis zur maximalen Rastergröße. Steht in einer importierten Datei ein Wert, der nicht angeboten wird, wird er zusätzlich angezeigt, bis Sie einen gültigen Wert wählen. Die Wochen für interne Duelle dürfen höchstens so groß sein wie die Anzahl der Spieltage des kleinsten Rasters (minimale Rastergröße − 1); 0 bedeutet, dass interne Duelle nicht vorgezogen werden. Denselben Wert stellen Sie auch auf der Seite „Datenimport" über **Interne Duelle möglichst vorziehen bis Spielwoche:** ein (siehe [3. Datenimport](03_datenimport.md)).
   - **Altersklassen**: eine Altersklasse pro Zeile.
   - **Spielplan für Raster**: Wählen Sie die Rastergröße aus. Die Tabelle enthält eine Zeile je Schlüsselzahl und eine Spalte je Spieltag. Jede Zelle enthält `H` (Heimspiel) oder `A` (Auswärtsspiel) und die Schlüsselzahl des Gegners, z.B. `H6`. Zellen mit Heimspiel sind grün, Zellen mit Auswärtsspiel blau und ungültige Einträge rot hinterlegt. Die Zeile **Heim : Auswärts** zeigt je Spieltag die Anzahl der Heim- und Auswärtsspiele; sie ist rot hinterlegt, wenn die Anzahlen ungleich sind oder an diesem Spieltag nicht jede Schlüsselzahl ein Spiel hat. Zur Auswahl stehen alle geraden Rastergrößen von der minimalen bis zur maximalen Rastergröße sowie jede weitere Rastergröße bis zur maximalen, für die ein Spielplan vorhanden ist (z.B. aus einer importierten Datei). Wird die maximale Rastergröße erhöht, erscheint das neue Raster mit einem leeren Spielplan.
   - **Doppelrunde**: Das Kontrollkästchen neben der Rasterauswahl legt fest, ob die ausgewählte Rastergröße als Doppelrunde gespielt wird (siehe unten).
3. Klicken Sie auf **Prüfen**, um die Konfiguration zu prüfen (siehe unten).
4. Klicken Sie auf **Übernehmen**. Ist die Konfiguration gültig, wird sie übernommen; die Seite bestätigt dies mit „Die Konfiguration wurde übernommen." und bleibt geöffnet. Ist sie ungültig, erscheint eine Fehlermeldung, und die Probleme werden unter **Plausibilitätsprüfung** aufgelistet.

Solange Änderungen noch nicht übernommen sind, zeigt die Seite den Hinweis **Nicht übernommene Änderungen**. **Änderungen verwerfen** lädt wieder die aktuell gültige Konfiguration; auch beim Verlassen der Seite gehen nicht übernommene Änderungen verloren. Mit **Standard laden** wird die Standardkonfiguration auf die Seite geladen; übernommen wird sie erst mit **Übernehmen**.

**Doppelrunde:** Jede Rastergröße kann als einfache Runde oder als Doppelrunde gespielt werden. Bei Raster n hat eine einfache Runde n − 1 Spieltage, eine Doppelrunde 2 × (n − 1). Setzen Sie für die ausgewählte Rastergröße das Häkchen **Doppelrunde**, werden die Spieltage 1 bis n − 1 als Spieltage n bis 2 × (n − 1) wiederholt – mit denselben Gegnern, aber getauschtem Heimrecht. Entfernen Sie das Häkchen, werden die Spieltage der Rückrunde wieder gelöscht. Andere Rastergrößen sind davon nicht betroffen. Die Rückrunde kann anschließend wie jeder andere Spieltag in der Tabelle bearbeitet werden.

In der Standardkonfiguration wird die Rastergröße 6 als Doppelrunde gespielt, und zwar mit einer eigenen Rückrunde statt einer gespiegelten Hinrunde; alle anderen Rastergrößen werden als einfache Runde gespielt. Eine Konfiguration ohne Angabe zur Doppelrunde (z.B. eine Datei einer älteren Programmversion) spielt alle Rastergrößen als einfache Runde.

Eine Gruppe, deren Rastergröße als Doppelrunde gespielt wird, hat doppelt so viele Spieltage. Das gilt für die Generierung ebenso wie für den Dialog „Zusatz" (siehe [5.3](05_startbildschirm.md#53-zusaetzliche-einstellungen-fuer-einzelne-teams)) und die Spalte **Heim/Auswärts** der Übersicht. Die maximale Abweichung für ähnliche Schlüsselzahlen wird über beide Runden zusammen gezählt, und für parallele und ähnliche Schlüsselzahlen gilt bei einer Doppelrunde eine etwas großzügigere Regel (siehe [A.4 Schlüsselzahlen und Spielplan](A_datenmodell.md#a4-schluesselzahlen-und-spielplan)).

> **Ansicht: Seite „Konfiguration"**
>
> Die Seite „Konfiguration" mit einer noch nicht übernommenen, fehlerhaften Änderung im Spielplan für Raster 12: Die Zeile **Heim : Auswärts** ist am ersten Spieltag rot hinterlegt, und unter **Plausibilitätsprüfung** sind die gefundenen Probleme aufgelistet.
>
> ![Seite „Konfiguration" mit Plausibilitätsprüfung](../png/074-konfiguration.png)

**Plausibilitätsprüfung:** Beim Importieren, Prüfen, Übernehmen und Exportieren wird die Konfiguration geprüft. Neben Formfehlern (z.B. leere Altersklassen oder widersprüchliche Rastergrößen) wird geprüft, dass
- jede gerade Rastergröße von der minimalen bis zur maximalen Rastergröße einen vollständigen Spielplan hat, also eine Zeile für jede Schlüsselzahl; die minimale Rastergröße muss gerade sein,
- jede Schlüsselzahl an jedem Spieltag ihres Rasters ein Heim- oder Auswärtsspiel hat (bei Raster n sind das n − 1 Spieltage, bei einer Doppelrunde 2 × (n − 1)),
- an jedem Spieltag gleich viele Heim- wie Auswärtsspiele stattfinden,
- die Gegner zueinander passen: Spielt Schlüsselzahl 1 an einem Spieltag gegen 6, muss 6 an diesem Spieltag gegen 1 spielen, und eine der beiden hat ein Heim-, die andere ein Auswärtsspiel. Zwei Schlüsselzahlen treffen nur einmal aufeinander, bei einer Doppelrunde genau einmal in der Hinrunde und genau einmal in der Rückrunde; ein Verstoß wird mit Raster, Schlüsselzahl, Runde (**Hinrunde** / **Rückrunde**) und Gegner gemeldet,
- jede als Doppelrunde eingetragene Rastergröße zwischen 2 und der maximalen Rastergröße liegt,
- die Wochen für interne Duelle die Anzahl der Spieltage des kleinsten Rasters (minimale Rastergröße − 1) nicht überschreiten.

Alle gefundenen Probleme werden unter **Plausibilitätsprüfung** aufgelistet, z.B. „Raster 10, Spieltag 1: 4 Heim- und 6 Auswärtsspiele. Es müssen gleich viele sein.“ (siehe auch [9. Fehlerbehebung](09_fehlerbehebung.md)). Eine ungültige Konfiguration wird weder übernommen noch exportiert.

Beim Übernehmen werden alle bestehenden Einstellungen (Spielpläne, Voreinstellungen der Referenzraster, Rastergrößen, Altersklassen, interne Spielwochen, max. Abweichung, Doppelrunden) vollständig ersetzt. Die übernommene Konfiguration bleibt für die weitere Arbeit in Kraft – auch beim Laden eines Zwischenstands aus einer JSON-Datei (siehe [3.3 Laden aus Datei](03_datenimport.md#33-laden-aus-datei)) und beim Laden eines Backups (siehe [7.1 Backup laden](#71-backup-laden)). Das Kontrollkästchen und die Auswahlliste **Interne Duelle möglichst vorziehen bis Spielwoche:** auf der Seite „Datenimport" zeigen danach den übernommenen Wert für die Wochen für interne Duelle; bei 0 ist das Kontrollkästchen nicht aktiviert.
Die Referenzraster bereits geladener Daten bleiben dabei erhalten. Nur wenn die neue Konfiguration für eines davon keinen Spielplan enthält, gilt ihre Voreinstellung; Schlüsselzahlen-Paare außerhalb des neuen Bereichs werden dann zurückgesetzt, und ein Hinweis nennt die betroffenen Vereine.
Um die Voreinstellungen der Referenzraster für neue Daten zu ändern, tragen Sie die gewünschten Werte unter **Allgemein** ein und klicken auf **Übernehmen**.

**Konfiguration exportieren:**
1. Klicken Sie auf der Seite **Konfiguration** auf **Exportieren**.
2. Die Konfiguration wird als JSON-Datei `Config.json` in den Browser-Downloads-Ordner heruntergeladen.

Exportiert wird die Konfiguration so, wie sie auf der Seite angezeigt wird, auch mit noch nicht übernommenen Änderungen.

**Konfiguration importieren:**
1. Klicken Sie auf der Seite **Konfiguration** auf **Importieren**.
2. Wählen Sie im Dateiauswahl-Dialog die gewünschte JSON-Konfigurationsdatei aus.

Die Konfiguration aus der Datei wird auf die Seite geladen und sofort geprüft. Angewendet wird sie erst mit **Übernehmen**; eine fehlerhafte Datei kann also zunächst auf der Seite korrigiert werden. Eine Datei, die keine Konfiguration im JSON-Format enthält, wird mit einer Fehlermeldung abgewiesen.

## 7.5 CSV exportieren und importieren (historisches Format)

Für den Austausch mit älteren Versionen des Programms steht ein CSV-basiertes Datenformat zur Verfügung.
Es besteht aus drei CSV-Dateien: `Staffeln.csv` (Gruppen und Mannschaften mit Schlüsselzahlen), `Vereine.csv` (Vereins-Schlüsselzahlen und Partnerschaften) und `Beziehungen.csv` (Spielwochen und Spieltagsvorgaben je Mannschaft).

**CSV exportieren:**
1. Klicken Sie in der Seitenleiste auf **CSV exportieren (historisch)**.
2. Die Dateien werden als eine ZIP-Datei `Historical.zip` in den Browser-Downloads-Ordner heruntergeladen.

**CSV importieren:**
1. Klicken Sie in der Seitenleiste auf **CSV importieren (historisch)**.
2. Wählen Sie im Dateiauswahl-Dialog die gewünschte ZIP-Datei aus.

Beachten Sie, dass dieses Format nur für die Kompatibilität mit älteren Programmversionen vorgesehen ist.
Es enthält keine Referenzraster; beim Import gelten die Voreinstellungen der Konfiguration.
Für die normale Nutzung empfiehlt sich das JSON-basierte Speicherformat (siehe [3.3 Laden aus Datei](03_datenimport.md#33-laden-aus-datei)).

## 7.6 Log exportieren

Die Anwendung protokolliert die Generierungsläufe der aktuellen Sitzung:

1. Klicken Sie in der Seitenleiste auf **Log exportieren**. Der Eintrag ist verfügbar, sobald in dieser Sitzung mindestens eine Generierung durchgeführt wurde.
2. Die Datei `Log.csv` wird direkt in den Browser-Downloads-Ordner heruntergeladen.

Sie enthält je Generierungslauf den Zeitstempel, die Laufzeit, die Anzahl der Konflikte und den Status.

## 7.7 Entwickler-Tests

Die Seite **Entwickler-Tests** dient zum Testen des Generierungsalgorithmus und ist für die normale Anwendung nicht notwendig. Sie öffnen sie über den Eintrag **Entwickler-Tests** in der Seitenleiste.

- **Laufzeit je Instanz (Sekunden)**: maximale Laufzeit der Generierung für jede einzelne Testinstanz. Ein Testlauf darf insgesamt nicht länger dauern als eine Generierung (300 Sekunden): Die Anzahl der Testinstanzen mal die Laufzeit je Instanz darf 300 nicht überschreiten. Die **Generator-Tests** umfassen 30 Instanzen, also höchstens 10 Sekunden je Instanz; bei **Tests aus Datei** zählen nur die gültigen Testdateien. Ist die Laufzeit zu groß, wird kein Test ausgeführt, und die Meldung nennt die größte mögliche Laufzeit je Instanz.
- **Generator-Tests**: Startet automatisierte Tests mit vom Programm erzeugten Testinstanzen.
- **Tests aus Datei**: Öffnet einen Dateiauswahl-Dialog, in dem Sie eine oder mehrere Testdateien (`*.csv`) auswählen. Die gültigen Testdateien werden ausgeführt; Dateien, die keine gültigen Testdateien sind, werden nach dem Testlauf mit dem Grund aufgelistet. Ist keine der ausgewählten Dateien gültig, wird kein Test ausgeführt, und alle Dateien werden aufgelistet.
- **Abbrechen**: Bricht einen laufenden Test ab.

Während des Testlaufs zeigt ein Fortschrittsbalken den Stand an. Die Ergebnistabelle listet je Testinstanz die Nummer, den Namen, den Status, die Anzahl der Konflikte und die Laufzeit in Sekunden.

---

[← 6. Schlüsselzahlen generieren](06_generierung.md) | [Inhaltsverzeichnis](README.md) | [8. Typischer Arbeitsablauf →](08_arbeitsablauf.md)
