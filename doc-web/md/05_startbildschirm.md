[← 4. Manuelle Eingabe](04_manuelle_eingabe.md) | [Inhaltsverzeichnis](README.md) | [6. Schlüsselzahlen generieren →](06_generierung.md)

---

# 5. Übersicht

Die **Übersicht** ist die zentrale Arbeitsfläche der Web-Anwendung und wird über den Link **Übersicht** in der Seitenleiste aufgerufen.
Sie ist erst erreichbar, nachdem Daten geladen wurden.

Im oberen Bereich der Übersicht befinden sich links drei Kennzahlen-Kacheln (Anzahl der Gruppen, Teams und Vereine) und rechts die folgenden Schaltflächen:

- **Generieren**: Startet die automatische Schlüsselzahlgenerierung (siehe [6. Schlüsselzahlen generieren](06_generierung.md)).
- **Backup laden**: Öffnet ein Dropdown-Menü mit den Sicherheitskopien der aktuellen Sitzung (siehe [7.1 Backup laden](07_sonstige_funktionen.md#71-backup-laden)).
- **Schlüssel löschen**: Löscht nach einer Sicherheitsabfrage alle zugewiesenen Mannschafts- und Vereins-Schlüsselzahlen. Diese Aktion kann über **Rückgängig** (**Strg+Z**) rückgängig gemacht und über **Wiederherstellen** (**Strg+Y**) wiederhergestellt werden.
- **↶ Rückgängig** (oder **Strg+Z**): Letzte Änderung rückgängig machen.
- **↷ Wiederherstellen** (oder **Strg+Y**): Rückgängig gemachte Änderung wiederherstellen.
- **Speichern** (oder **Strg+S**): Lädt die aktuellen Daten als `Data.json` herunter.

Unterhalb der Kacheln und Schaltflächen erinnert ein Hinweis daran, dass Backups nur in diesem Browser gespeichert werden und die Daten regelmäßig über **Speichern** dauerhaft gesichert werden sollten (siehe [7.1 Backup laden](07_sonstige_funktionen.md#71-backup-laden)).

Darunter befindet sich eine Umschaltleiste, mit der zwischen den beiden Ansichten der Datentabelle gewechselt wird:

- **Gruppenansicht**: Zeigt alle Mannschaften einer ausgewählten Gruppe an.
- **Vereinsansicht**: Zeigt alle Mannschaften eines ausgewählten Vereins gruppenübergreifend an.

Die folgenden Abschnitte beschreiben beide Ansichten sowie die Möglichkeit, zusätzliche Einstellungen für einzelne Teams vorzunehmen.

## 5.1 Vereinsansicht

In der Vereinsansicht wählen Sie in der linken Spalte einen Verein aus der Liste aus.
Jeder Listeneintrag zeigt den Vereinsnamen sowie die Anzahl seiner Mannschaften.
Daraufhin werden alle Mannschaften dieses Vereins in der Tabelle rechts angezeigt.

Oberhalb der Tabelle befinden sich vier Dropdown-Menüs (`A`, `B`, `X`, `Y`) mit `-` (keine Schlüsselzahl) und den Schlüsselzahlen 1 bis zum Referenzraster der jeweiligen Spielwochen.
Hier können Sie die Schlüsselzahlen auf Vereinsebene einstellen (komfortabler geht dies über die Seite [4. Manuelle Eingabe: Vereinstabelle](04_manuelle_eingabe.md#linke-spalte-vereinstabelle)).
Die Werte A und B bzw. X und Y sind jeweils aneinander gekoppelt: Wenn Sie eine Schlüsselzahl für A eingeben, wird die entgegengesetzte Schlüsselzahl für B automatisch berechnet (und umgekehrt).
Die Dropdown-Menüs zeigen immer ein gegenläufiges Paar an: Sind die gespeicherten Schlüsselzahlen keines (z.B. aus einer Datei einer älteren Programmversion), ergibt sich die Schlüsselzahl für B aus der für A (bzw. Y aus X).
Sobald ein Generierungsergebnis vorliegt, sind die vier Dropdown-Menüs gesperrt, damit die Vereins-Schlüsselzahlen nicht im Widerspruch zu den Schlüsselzahlen der Mannschaften stehen. Nach **Schlüssel löschen** sind sie wieder bearbeitbar.

### Tabellenspalten

| Spalte | Bedeutung |
|--------|-----------|
| Woche | Zugeordnete Spielwoche (A, B, X, Y oder leer). Bearbeitung: Klicken Sie auf das Dropdown-Menü in der Zelle und wählen Sie die gewünschte Woche. |
| Team | Name der Mannschaft |
| Gruppe | Name der Gruppe, in der die Mannschaft spielt |
| Wunsch | Mögliche Schlüsselzahlen, abgeleitet aus der Vereins-Schlüsselzahl für die Spielwoche der Mannschaft und umgerechnet auf das Raster ihrer Gruppe (gibt es mehrere parallele Schlüsselzahlen, werden alle angezeigt); leer, solange der Verein für diese Spielwoche keine Schlüsselzahl hat |
| Schlüssel | Zugewiesene Schlüsselzahl nach der Generierung; bei Mannschaften ohne Spielwoche nach der Generierung ein Dropdown-Menü (siehe [Nach der Generierung](#nach-der-generierung-schluesselzahlen-aendern-und-heimauswaerts)) |
| Zusatz | Schaltfläche zum Öffnen des Zusatz-Dialogs (siehe [5.3 Zusätzliche Einstellungen für einzelne Teams](#53-zusaetzliche-einstellungen-fuer-einzelne-teams)) |
| Heim/Auswärts | Nur nach einer Generierung: Anzahl der Heim- und Auswärtsspiele der Mannschaft, z.B. `5H 4A` (siehe [Nach der Generierung](#nach-der-generierung-schluesselzahlen-aendern-und-heimauswaerts)) |

### Farbcodierung in der Vereinsansicht

Die Zeilen werden je nach Spielwoche farblich hervorgehoben:

| Spielwoche | Farbe | Bedeutung |
|------------|-------|-----------|
| A | Gelb | Spielwoche A |
| B | Orange | Spielwoche B |
| X | Blau | Spielwoche X |
| Y | Grün | Spielwoche Y |
| – | Weiß | Keine Spielwoche zugeordnet |

### Spielwochenzuordnung

In der Spalte "Woche" ist für jede Mannschaft ein Dropdown-Menü sichtbar.
Klicken Sie darauf und wählen Sie den Buchstaben der Spielwoche (`A`, `B`, `X`, `Y`).
Um die Zuordnung zu entfernen, wählen Sie den leeren Eintrag (`-`).

> **Beispiel: Vereinsansicht ohne Schlüsselzahlen-Vorgabe**
>
> Der folgende Screenshot zeigt alle Mannschaften von Borussia Duesseldorf mit entsprechender farblicher Codierung für die Spielwoche.
> Vor der Generierung sind sowohl die Spalte "Schlüssel" als auch die Spalte "Wunsch" leer, da der Verein keine Schlüsselzahlenvorgabe von einer höheren Gliederungsebene hat:
>
> ![Vereinsansicht ohne Schlüsselzahlvorgaben](../png/051-vereinssicht-ohne-vorgabe.png)

> **Beispiel: Vereinsansicht mit Schlüsselzahlen-Vorgabe**
>
> Der folgende Screenshot zeigt die Mannschaften von SV Werder Bremen. Oberhalb der Tabelle sind die Dropdown-Menüs A, B, X und Y zu sehen, in denen die Vorgabewerte eingestellt sind (A = 10, B = 4, X = 8, Y = 3). Die Zeilen sind entsprechend ihrer Spielwoche farblich hervorgehoben. Die Spalte "Schlüssel" ist auch bei diesem Verein leer, die Spalte "Wunsch" blendet die Schlüsselzahl(en) vor, die bei der entsprechenden Spielwoche benötigt werden.
>
> ![Vereinsansicht mit vorgegebenen Schlüsselzahlen](../png/051-vereinssicht-mit-vorgabe.png)

## 5.2 Gruppenansicht

Die Gruppenansicht gibt einen Überblick über alle Teams einer Gruppe.
Wählen Sie dazu in der linken Spalte die gewünschte Gruppe aus der Liste aus.
Jeder Listeneintrag zeigt den Gruppennamen sowie die Teamanzahl und die Rastergröße.

Oberhalb der Tabelle erscheint das Feld **Raster**, in dem die Rastergröße der Gruppe ausgewählt werden kann (eine komfortablere Alternative bietet die Seite [4. Manuelle Eingabe: Gruppentabelle](04_manuelle_eingabe.md#linke-spalte-gruppentabelle)).
Angeboten werden nur zulässige Rastergrößen: gerade Zahlen, die mindestens so groß sind wie die Anzahl der Mannschaften in der Gruppe (aufgerundet auf eine gerade Zahl), bis maximal 14. Für eine Gruppe mit 11 Mannschaften stehen also z.B. nur die Rastergrößen 12 und 14 zur Auswahl; eine kleinere Rastergröße wird erst angeboten, wenn Mannschaften aus der Gruppe entfernt wurden.
Die maximale Rastergröße gilt nur für die Standard-Konfiguration. Durch das Bearbeiten oder Laden einer anderen Konfiguration (siehe [7.4 Konfiguration bearbeiten](07_sonstige_funktionen.md#74-konfiguration-bearbeiten)) können beliebig große Raster verwendet werden.
Nach der Generierung ist das Feld **Raster** gesperrt, weil eine andere Rastergröße nicht mehr zu den vergebenen Schlüsselzahlen passen würde. Das gilt auch, wenn ein gespeichertes Ergebnis wieder geladen wird. Um die Rastergröße zu ändern, laden Sie am besten das Backup von vor der Generierung (siehe [7.1 Backup laden](07_sonstige_funktionen.md#71-backup-laden)): Damit wird der Stand vor der Generierung sauber wiederhergestellt. Alternativ wird das Feld auch wieder freigegeben, wenn alle Schlüsselzahlen gelöscht werden.

Rechts neben dem Feld **Raster** befindet sich die Schaltfläche **Heim/Auswärts ausgleichen**. Sie verteilt die Schlüsselzahlen der Mannschaften ohne Spielwoche der ausgewählten Gruppe so, dass Heim- und Auswärtsspiele aller Mannschaften der Gruppe möglichst ausgeglichen sind; Mannschaften mit Spielwoche behalten ihre Schlüsselzahl. Das Ergebnis wird sofort übernommen und kann mit **Rückgängig** in einem Schritt zurückgenommen werden. Ein blauer Hinweis im oberen Bereich der Übersicht nennt die Summe der Abweichungen vorher und nachher; wird das Ausgleichen abgelehnt, erscheint stattdessen eine rote Fehlermeldung. Wie das Ausgleichen genau funktioniert und wann es abgelehnt wird, beschreibt Abschnitt [6.3 Abschluss der Generierung](06_generierung.md#heim-und-auswaertsspiele-ausgleichen); nach jeder Generierung wird es ohnehin einmal automatisch für alle Gruppen ausgeführt.

### Tabellenspalten in der Gruppenansicht

Die Tabelle zeigt folgende Spalten (die Spalte "Woche" ist in der Gruppenansicht *nicht* sichtbar). Vor der Generierung sind alle Spalten nur zur Anzeige verfügbar; danach kann die Schlüsselzahl von Mannschaften ohne Spielwoche geändert werden (siehe unten).

| Spalte | Bedeutung |
|--------|-----------|
| Team | Name der Mannschaft |
| Gruppe | Name der Gruppe |
| Wunsch | Benötigte Schlüsselzahl(en) |
| Schlüssel | Zugewiesene oder vorgegebene Schlüsselzahl; bei Mannschaften ohne Spielwoche nach der Generierung ein Dropdown-Menü |
| Zusatz | Schaltfläche zum Öffnen des Zusatz-Dialogs (siehe [5.3](#53-zusaetzliche-einstellungen-fuer-einzelne-teams)) |
| Heim/Auswärts | Nur nach einer Generierung: Anzahl der Heim- und Auswärtsspiele der Mannschaft, z.B. `5H 4A` |

### Farbcodierung in der Gruppenansicht

In der Gruppenansicht werden die Zeilen nach dem Zuweisungsstatus eingefärbt:

| Farbe | Bedeutung |
|-------|-----------|
| Grün | Gültige Schlüsselzahl zugewiesen, die den Wunsch-Schlüsselzahlen entspricht und in der Gruppe eindeutig ist; *oder*: Team hat keine Spielwochen-Vorgabe, aber Spieltag-Vorgaben (Heimspiel, Auswärtsspiel, Spielfrei), und die zugewiesene Schlüsselzahl erfüllt alle Heim- und Auswärtsvorgaben |
| Blau | Team hat eine Spielwoche und Wunsch-Schlüsselzahlen (Vorgabe durch höhere Ebene), aber noch keine zugewiesene Schlüsselzahl |
| Gelb | Team hat eine Spielwochen-Vorgabe, der Verein hat aber keine Schlüsselzahlen-Vorgabe durch eine höhere Ebene; *oder*: Team hat keine Spielwochen-Vorgabe, aber Spieltag-Vorgaben (Heimspiel, Auswärtsspiel, Spielfrei) und noch keine Schlüsselzahl |
| Orange | Schlüsselzahl stimmt nicht mit den Wunsch-Schlüsselzahlen überein; *oder*: die zugewiesene Schlüsselzahl ist in der Gruppe doppelt vergeben (ungelöster Konflikt); *oder*: Team hat keine Spielwochen-Vorgabe, und die zugewiesene Schlüsselzahl verletzt eine seiner Heim- oder Auswärtsvorgaben. Ein nicht erfüllter Spielfreiwunsch färbt die Zeile nicht orange, da Spielfreiwünsche nur möglichst berücksichtigt werden |
| Weiß | Team hat keine Spielwoche und keine Spieltag-Vorgaben |

Die Gruppenansicht eignet sich besonders zur **Kontrolle nach der Generierung**, da hier auf einen Blick alle Schlüsselzahlen einer Gruppe sichtbar sind.
Orange eingefärbte Zeilen weisen auf Konflikte hin, die auch im Nachgang über den Link **Konflikte auflösen** in der Seitenleiste (siehe [6.2 Konflikte auflösen](06_generierung.md#62-konflikte-aufloesen)) behoben werden können.

> **Beispiel: Gruppenansicht – Erwachsene Bezirksoberliga vor der Generierung**
>
> Der folgende Screenshot zeigt die Erwachsene Bezirksoberliga (Rastergröße 12, 12 Teams) im Zustand *vor* der Generierung.
> Zu diesem Zeitpunkt waren viele Spielwochen bereits zugeordnet, aber die Schlüsselzahlen noch nicht vergeben:
>
> ![Gruppenansicht – Übersicht](../png/052-gruppensicht.png)
>
> Hier sind drei Farben zu erkennen:
> - **Blau**: Teams, deren Verein bereits eine vorgegebene Schlüsselzahl hat (z.B. SV Werder Bremen mit A=10). Die Wunsch-Schlüsselzahlen können berechnet werden, aber die Mannschafts-Schlüsselzahl fehlt noch.
> - **Gelb**: Teams, deren Verein noch keine Schlüsselzahl hat (z.B. Borussia Duesseldorf, BV Borussia Dortmund). Es können weder Wunsch noch Schlüsselzahl angezeigt werden.
> - **Weiß**: 1. FC Saarbrücken-TT I hat keine Spielwoche (Woche = `-`) und somit auch keine Wunsch-Schlüsselzahl.

### Nach der Generierung: Schlüsselzahlen ändern und Heim/Auswärts

Sobald ein Generierungsergebnis vorliegt, ändern sich Gruppen- und Vereinsansicht wie folgt (bis die Schlüsselzahlen über **Schlüssel löschen** gelöscht werden):

- **Spalte „Heim/Auswärts"**: Ganz rechts zeigt eine zusätzliche Spalte für jede Mannschaft die Anzahl ihrer Heim- und Auswärtsspiele, z.B. `5H 4A` für 5 Heim- und 4 Auswärtsspiele. Gezählt werden nur Spiele gegen Schlüsselzahlen, die eine andere Mannschaft der Gruppe hat: Ist eine Schlüsselzahl unbesetzt, ist die Mannschaft an dem Spieltag, an dem sie gegen diese Schlüsselzahl spielen würde, spielfrei. Wird die Rastergröße der Gruppe als Doppelrunde gespielt, zählen beide Runden. Eine Mannschaft ohne Schlüsselzahl zeigt `–`.
- **Schlüsselzahl von Mannschaften ohne Spielwoche**: In der Spalte **Schlüssel** erscheint bei Mannschaften ohne Spielwoche ein Dropdown-Menü. Es bietet die eigene Schlüsselzahl der Mannschaft und alle anderen Schlüsselzahlen des Rasters an, die keine andere Mannschaft der Gruppe hat, die alle Spieltag-Vorgaben der Mannschaft erfüllen (Heimspiel, Auswärtsspiel und Spielfrei) und die keinen gerade erfüllten Spielfrei-Wunsch einer anderen Mannschaft brechen: Eine unbesetzte Schlüsselzahl, gegen die eine andere Mannschaft an einem ihrer Spielfrei-Tage spielen würde, wird nicht angeboten, denn mit ihr hätte diese Mannschaft an dem Tag ein Spiel. Einen leeren Eintrag gibt es nicht: Eine Schlüsselzahl kann nur gegen eine freie getauscht, aber nicht entfernt werden. Nach jeder Auswahl werden die angebotenen Schlüsselzahlen aktualisiert, und die Änderung kann rückgängig gemacht werden. So können Sie z.B. die Heim-/Auswärtsbilanz einzelner Mannschaften gezielt verbessern.
- **Vereins-Schlüsselzahlen**: Die Dropdown-Menüs **A**, **B**, **X** und **Y** der Vereinsansicht sind gesperrt (siehe [5.1 Vereinsansicht](#51-vereinsansicht)).
- **Spielwoche und Zusatz-Vorgaben**: Das Dropdown-Menü in der Spalte „Woche" der Vereinsansicht ist gesperrt, und der Dialog „Zusatz" zeigt Spielwoche und Spieltag-Vorgaben nur noch an (siehe [5.3 Zusätzliche Einstellungen für einzelne Teams](#53-zusaetzliche-einstellungen-fuer-einzelne-teams)), damit sie nicht im Widerspruch zu den vergebenen Schlüsselzahlen stehen. Auch die Seite **Manuelle Eingabe** lässt sich dann nur noch ansehen (siehe [4. Manuelle Eingabe](04_manuelle_eingabe.md)).

## 5.3 Zusätzliche Einstellungen für einzelne Teams

Mit einem Klick auf das Bearbeiten-Symbol (Stift) in der Spalte **Zusatz** öffnet sich der Dialog "Zusatz".
Dieser Dialog ist sowohl in der Vereins- als auch in der Gruppenansicht verfügbar.
Hier können Sie folgende Einstellungen vornehmen:

### Spielwoche festlegen

Im Dropdown-Menü "Woche" können Sie die Spielwoche des Teams auswählen (`-`, `A`, `B`, `X`, `Y`).
Die Einstellung kann genauso über die Vereinsansicht in der Übersicht (Abschnitt 5.1) oder über die Manuelle Eingabe (Abschnitt [Rechte Spalte: Mannschaftstabelle](04_manuelle_eingabe.md#rechte-spalte-mannschaftstabelle)) vorgenommen werden.

### Heim- und Auswärtsspieltage festlegen

Unterhalb der Spielwochenauswahl befindet sich eine Tabelle mit zwei Spalten:

| Spalte | Bedeutung |
|--------|-----------|
| Spieltag | Nummer des Spieltags (1, 2, 3, …) |
| Heim / Auswärts | Dropdown-Menü mit den Optionen `-` (keine Vorgabe), `Heimspiel`, `Auswärtsspiel` oder `Spielfrei` |

Die Anzahl der angezeigten Spieltage wird dynamisch anhand der Rastergröße der Gruppe bestimmt.
Bei einer Gruppe mit Rastergröße 12 werden beispielsweise 11 Spieltage angezeigt, bei Rastergröße 10 entsprechend 9.
Wird die Rastergröße der Gruppe als Doppelrunde gespielt (siehe [7.4 Konfiguration bearbeiten](07_sonstige_funktionen.md#74-konfiguration-bearbeiten)), sind es doppelt so viele Spieltage (Hin- und Rückrunde). In der Standardkonfiguration gilt das für Rastergröße 6: Hier werden 10 statt 5 Spieltage angezeigt.

Mit `Spielfrei` tragen Sie einen Spielfreiwunsch ein: Die Generierung versucht dann, dem Team an diesem Spieltag kein Spiel zuzuweisen, sie garantiert es aber nicht. Feste Heim- und Auswärtsspiele hält die Generierung dagegen in jedem Fall ein. Weder Spielfrei- noch Heim-/Auswärtswünsche werden aus der Terminmeldung übernommen; sie werden ausschließlich hier eingetragen.

Bestätigen Sie Ihre Eingaben mit **Speichern** oder verwerfen Sie sie mit **Abbrechen**. Gespeicherte Änderungen können mit **Rückgängig** zurückgenommen werden (siehe [3.4 Rückgängig und Wiederherstellen](03_datenimport.md#34-rueckgaengig-und-wiederherstellen)).

**Hinweis:** Verwenden Sie diese Funktion sparsam, da sie die Schlüsselzahlfindung erheblich erschwert und unter Umständen eine gute Lösung verhindern kann.

**Nach der Generierung** öffnet sich der Dialog „Zusatz" nur noch zur Ansicht (das Stift-Symbol zeigt dann den Tooltip „Zusatz anzeigen"): Spielwoche und Spieltag-Vorgaben sind ausgegraut, statt des Hinweises zum sparsamen Einsatz erscheint ein Hinweis, dass sie nicht mehr geändert werden können, und es gibt nur noch die Schaltfläche **Schließen**. Um sie zu ändern, laden Sie das Backup von vor der Generierung (siehe [7.1 Backup laden](07_sonstige_funktionen.md#71-backup-laden)) oder löschen alle Schlüsselzahlen mit **Schlüssel löschen**.

> **Ansicht: Dialog „Zusatz"**
>
> Der Dialog „Zusatz" für Hertha BSC Berlin I (Erwachsene 3. Bezirksklasse 1) mit der Spielwochenauswahl oben, einem Hinweis zum sparsamen Einsatz von Heim-/Auswärtsvorgaben und der Tabelle für Heim-/Auswärtsvorgaben je Spieltag darunter. Die Anzahl der Spieltage richtet sich nach der Rastergröße der Gruppe (hier 11 Spieltage). Das geöffnete Dropdown-Menü zeigt die Optionen `-`, `Heimspiel`, `Auswärtsspiel` und `Spielfrei`.
>
> ![Dialog „Zusatz" – Zusätzliche Einstellungen für ein Team](../png/053-zusatzvorgaben.png)

## 5.4 Partnerschaften

Eine **Partnerschaft** legt fest, dass Abhängigkeiten zwischen Spielwochen unterschiedlicher Vereine bestehen.
Solche Vorgaben entstehen typischerweise durch gemeinsam genutzte Hallenzeiten oder organisatorische Abhängigkeiten zwischen zwei Vereinen.
Eine Partnerschaft *Verein A in Woche X* = *Verein B in Woche Y* bedeutet, dass Verein A in Woche X dieselbe Schlüsselzahl erhält wie Verein B in Woche Y. Haben die beiden Spielwochen unterschiedliche Referenzraster, erhalten die Vereine stattdessen parallele Schlüsselzahlen (siehe [A.4 Schlüsselzahlen und Spielplan](A_datenmodell.md#a4-schluesselzahlen-und-spielplan)).
Die Generierung hält Partnerschaften in jedem Fall ein.

Die Partnerschaftsfunktion ist in der **Vereinsansicht** verfügbar.
Wählen Sie zunächst in der linken Spalte den gewünschten Verein aus.
Oberhalb der Mannschaftstabelle erscheint daraufhin die Schaltfläche **Partner**.
Nach einem Klick darauf öffnet sich der Dialog **Partnerschaften**.

### Aufbau des Dialogs

Der Dialog zeigt eine Tabelle mit allen Partnerschaften des ausgewählten Vereins.
Jede Zeile beschreibt eine Partnerschaft nach dem Schema:

> *Verein A in Woche X* = *Verein B in Woche Y*

Die Spalten im Einzelnen:

| Spalte | Bedeutung |
|--------|-----------|
| Verein A | Immer der ausgewählte Verein (schreibgeschützt) |
| Woche | Spielwoche des ausgewählten Vereins (`A`, `B`, `X` oder `Y`) |
| Verein B | Partnerverein (Dropdown-Menü mit allen anderen Vereinen) |
| Woche | Spielwoche des Partnervereins (`A`, `B`, `X` oder `Y`) |
| ✕ | Löscht die Zeile |

Der ausgewählte Verein erscheint unabhängig davon, auf welcher Seite die Partnerschaft ursprünglich angelegt wurde, immer in der Spalte „Verein A".

> **Hinweis:** Es ist nicht möglich, einen Verein mit sich selbst als Partner einzutragen.
> Ebenso sind zwei Partnerschaften mit demselben Partnerverein unzulässig, die sich nur in einer der beiden Spielwochen unterscheiden (z.B. *A = A* und *A = B*): Sie widersprächen sich, weil die gegenläufigen Schlüsselzahlen eines Vereins dann gleich sein müssten. In diesem Fall erscheint eine Fehlermeldung, und der Dialog bleibt geöffnet, bis Sie die Partnerschaften korrigiert haben.

### Partnerschaft hinzufügen

Klicken Sie auf die Schaltfläche **+ Partnerschaft hinzufügen** unterhalb der Tabelle.
Eine neue Zeile wird eingefügt, in der der ausgewählte Verein bereits als Verein A eingetragen ist und beide Wochen auf `A` voreingestellt sind.
Wählen Sie den gewünschten Partnerverein im Dropdown-Menü der Spalte „Verein B" aus und passen Sie die Spielwochen bei Bedarf an.

### Partnerschaft entfernen

Klicken Sie in der entsprechenden Zeile auf die Schaltfläche **✕** in der letzten Spalte.
Die Zeile wird sofort entfernt.

### Änderungen speichern

Bestätigen Sie Ihre Eingaben mit **Speichern** oder verwerfen Sie sie mit **Abbrechen**.
Gespeicherte Partnerschaften werden in der aktuellen Sitzung dauerhaft hinterlegt und beim Export über **Speichern** (oder **Strg+S**) in die Datei `Data.json` einbezogen. Die Änderungen können mit **Rückgängig** zurückgenommen werden (siehe [3.4 Rückgängig und Wiederherstellen](03_datenimport.md#34-rueckgaengig-und-wiederherstellen)).

> **Beispiel: Partnerschaft zwischen DJK Franz-Sales-Haus Essen und SV Union Velbert**
>
> DJK Franz-Sales-Haus Essen und SV Union Velbert teilen sich eine Halle, sodass Abhängigkeiten zwischen den Mannschaften beider Vereine berücksichtigt werden müssen.
> In der Vereinsansicht wird DJK Franz-Sales-Haus Essen ausgewählt und die Schaltfläche **Partner** angeklickt.
> Der Dialog „Partnerschaften" zeigt daraufhin die folgende Zeile:
>
> | Verein A | Woche | Verein B | Woche | |
> |----------|-------|----------|-------|-|
> | DJK Franz-Sales-Haus Essen | A | SV Union Velbert | B | ✕ |
>
> ![Dialog „Partnerschaften" – DJK Franz-Sales-Haus Essen und SV Union Velbert](../png/054-partnerschaften.png)

---

[← 4. Manuelle Eingabe](04_manuelle_eingabe.md) | [Inhaltsverzeichnis](README.md) | [6. Schlüsselzahlen generieren →](06_generierung.md)
