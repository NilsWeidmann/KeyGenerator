[← 4. Datenimport](04_datenimport.md) | [Inhaltsverzeichnis](README.md) | [6. Schlüsselzahlen generieren →](06_generierung.md)

---

# 5. Startbildschirm

Die folgenden Abschnitte beschreiben die beiden Ansichten der Datentabelle sowie die Möglichkeit, zusätzliche Einstellungen für einzelne Teams vorzunehmen.

## 5.1 Vereinssicht

In der Vereinssicht wählen Sie im Dropdown-Menü "Vereine" einen Verein aus.
Daraufhin werden alle Mannschaften dieses Vereins in der Tabelle rechts angezeigt.
Die Spielwoche kann bearbeitet werden, alle anderen Spalten sind nur zur Anzeige vorhanden.

### Tabellenspalten

| Spalte | Bedeutung |
|--------|-----------|
| Woche | Zugeordnete Spielwoche (A, B, X, Y oder leer). Bearbeitung: Klicken Sie in die Zelle und geben Sie die gewünschte Woche ein. |
| Team | Name der Mannschaft |
| Gruppe | Name der Gruppe, in der die Mannschaft spielt |
| Wunsch | Mögliche Schlüsselzahlen, abgeleitet aus der Vereins-Schlüsselzahl für die Spielwoche der Mannschaft und umgerechnet auf das Raster ihrer Gruppe (gibt es mehrere parallele Schlüsselzahlen, werden alle angezeigt); leer, solange der Verein für diese Spielwoche keine Schlüsselzahl hat |
| Schlüssel | Zugewiesene Schlüsselzahl nach der Generierung |

### Farbcodierung in der Vereinssicht

Die Zeilen werden je nach Spielwoche farblich hervorgehoben:

| Spielwoche | Farbe | Bedeutung |
|------------|-------|-----------|
| A | Gelb | Spielwoche A |
| B | Orange | Spielwoche B |
| X | Blau | Spielwoche X |
| Y | Grün | Spielwoche Y |
| – | Weiß | Keine Spielwoche zugeordnet |

### Schlüsselzahlen auf Vereinsebene

Oberhalb der Tabelle befinden sich vier Dropdown-Menüs (`A`, `B`, `X`, `Y`) mit `-` (keine Schlüsselzahl) und den Schlüsselzahlen 1 bis zum Referenzraster der jeweiligen Spielwochen.
Hier können Sie die Schlüsselzahlen auf Vereinsebene einstellen (deutlich komfortabler geht dies über das Fenster zur manuellen Dateneingabe, Abschnitt [4.2 Manueller Datenimport](04_datenimport.md#mittlere-seite-vereinstabelle)).
Die Werte A und B bzw. X und Y sind jeweils aneinander gekoppelt: Wenn Sie eine Schlüsselzahl für A eingeben, wird die entgegengesetzte Schlüsselzahl für B automatisch berechnet (und umgekehrt).



### Spielwochenzuordnung

Um einem Team eine Spielwoche zuzuordnen, klicken Sie in der Spalte "Woche" in die entsprechende Zeile und geben Sie den Buchstaben der Spielwoche ein (`A`, `B`, `X`, `Y`).
Um die Zuordnung zu entfernen, geben Sie `-` ein oder lassen das Feld leer.
Groß- und Kleinschreibung wird toleriert.

> **Beispiel: Vereinssicht ohne Schlüsselzahlen-Vorgabe**
>
> Der folgende Screenshot zeigt alle Mannschaften von Borussia Duesseldorf mit entsprechender farblicher Codierung für die Spielwoche.
> Vor der Generierung sind sowohl die Spalte "Schlüssel" als auch die Spalte "Wunsch" leer, da der Verein keine Schlüsselzahlenvorgabe von einer höheren Gliederungsebene hat:
>
> ![Vereinssicht ohne Schlüsselzahlvorgaben](../png/051-vereinssicht-ohne-vorgabe.png)

> **Beispiel: Vereinssicht mit Schlüsselzahlen-Vorgabe**
>
> Der folgende Screenshot zeigt die Mannschaften von SV Werder Bremen. Oberhalb der Tabelle sind die Dropdown-Menüs A, B, X und Y zu sehen, in denen die Vorgabewerte eingestellt sind (A = 10, B = 4, X = 8, Y = 3). Die Zeilen sind entsprechend ihrer Spielwoche farblich hervorgehoben. Die Spalte "Schlüssel" ist auch bei diesem Verein leer, die Spalte "Wunsch" blendet die Schlüsselzahl(en) vor, die bei der entsprechenden Spielwoche benötigt werden.
>
> ![Vereinssicht mit vorgegebenen Schlüsselzahlen](../png/051-vereinssicht-mit-vorgabe.png)

## 5.2 Gruppensicht

Die Gruppensicht gibt einen Überblick über alle Teams einer Gruppe.
Wählen Sie dazu im Dropdown-Menü "Gruppen" die gewünschte Gruppe aus.

Neben dem Dropdown-Menü erscheint das Feld **Raster**, in dem die Rastergröße der Gruppe angezeigt und ausgewählt werden kann (eine komfortablere Alternative bietet dafür die manuelle Dateneingabe, Abschnitt [4.2 Manueller Datenimport](04_datenimport.md#linke-seite-gruppentabelle)).
Angeboten werden nur zulässige Rastergrößen: gerade Zahlen, die mindestens so groß sind wie die Anzahl der Mannschaften in der Gruppe (aufgerundet auf eine gerade Zahl), bis maximal 14. Für eine Gruppe mit 11 Mannschaften stehen also z.B. nur die Rastergrößen 12 und 14 zur Auswahl; eine kleinere Rastergröße wird erst angeboten, wenn Mannschaften aus der Gruppe entfernt wurden.
Die maximale Rastergröße gilt nur für die Standard-Konfiguration. Durch das Bearbeiten oder Laden einer anderen Konfiguration (siehe [7.5 Konfiguration bearbeiten](07_sonstige_funktionen.md#75-konfiguration-bearbeiten)) können beliebig große Raster verwendet werden.
Nach der Generierung ist das Feld **Raster** gesperrt, weil eine andere Rastergröße nicht mehr zu den vergebenen Schlüsselzahlen passen würde. Das gilt auch, wenn ein gespeichertes Ergebnis wieder geladen wird. Um die Rastergröße zu ändern, laden Sie am besten das Backup von vor der Generierung (siehe [7.1 Backup laden](07_sonstige_funktionen.md#71-backup-laden)): Damit wird der Stand vor der Generierung sauber wiederhergestellt. Alternativ wird das Feld auch wieder freigegeben, wenn alle Schlüsselzahlen gelöscht werden.

Unterhalb des Feldes **Raster**, rechts neben der Beschriftung **Bearbeiten:**, befindet sich der Button **Heim/Auswärts ausgleichen**. Er verteilt die Schlüsselzahlen der Mannschaften ohne Spielwoche der ausgewählten Gruppe so, dass Heim- und Auswärtsspiele aller Mannschaften der Gruppe möglichst ausgeglichen sind; Mannschaften mit Spielwoche behalten ihre Schlüsselzahl. Das Ergebnis wird sofort übernommen und kann mit **Rückgängig** in einem Schritt zurückgenommen werden. Eine Meldung nennt die Summe der Abweichungen vorher und nachher. Wie das Ausgleichen genau funktioniert und wann es abgelehnt wird, beschreibt Abschnitt [6.2 Abschluss der Generierung](06_generierung.md#heim-und-auswaertsspiele-ausgleichen); nach jeder Generierung wird es ohnehin einmal automatisch für alle Gruppen ausgeführt.

### Tabellenspalten in der Gruppensicht

Die Tabelle zeigt folgende Spalten (die Spalte "Woche" ist in der Gruppensicht *nicht* sichtbar), wobei alle Spalten nur zur Anzeige verfügbar sind:

| Spalte | Bedeutung |
|--------|-----------|
| Team | Name der Mannschaft |
| Gruppe | Name der Gruppe |
| Wunsch | Benötigte Schlüsselzahl(en) |
| Schlüssel | Zugewiesene oder vorgegebene Schlüsselzahl |

### Farbcodierung in der Gruppensicht

In der Gruppensicht werden die Zeilen nach dem Zuweisungsstatus eingefärbt:

| Farbe | Bedeutung |
|-------|-----------|
| Grün | Gültige Schlüsselzahl zugewiesen, die den Wunsch-Schlüsselzahlen entspricht und in der Gruppe eindeutig ist; *oder*: Team hat keine Spielwochen-Vorgabe, aber Spieltag-Vorgaben (Heimspiel, Auswärtsspiel, Spielfrei), und die zugewiesene Schlüsselzahl erfüllt alle Heim- und Auswärtsvorgaben |
| Blau | Team hat eine Spielwoche und Wunsch-Schlüsselzahlen (Vorgabe durch höhere Ebene), aber noch keine zugewiesene Schlüsselzahl |
| Gelb | Team hat eine Spielwochen-Vorgabe, der Verein hat aber keine Schlüsselzahlen-Vorgabe durch eine höhere Ebene; *oder*: Team hat keine Spielwochen-Vorgabe, aber Spieltag-Vorgaben (Heimspiel, Auswärtsspiel, Spielfrei) und noch keine Schlüsselzahl |
| Orange | Schlüsselzahl stimmt nicht mit den Wunsch-Schlüsselzahlen überein; *oder*: die zugewiesene Schlüsselzahl ist in der Gruppe doppelt vergeben (ungelöster Konflikt); *oder*: Team hat keine Spielwochen-Vorgabe, und die zugewiesene Schlüsselzahl verletzt eine seiner Heim- oder Auswärtsvorgaben. Ein nicht erfüllter Spielfreiwunsch färbt die Zeile nicht orange, da Spielfreiwünsche nur möglichst berücksichtigt werden |
| Weiß | Team hat keine Spielwoche und keine Spieltag-Vorgaben |

Die Gruppensicht eignet sich besonders zur **Kontrolle nach der Generierung**, da hier auf einen Blick alle Schlüsselzahlen einer Gruppe sichtbar sind.
Orange eingefärbte Zeilen weisen auf Konflikte hin, die auch im Nachgang über **Sonstiges** → **Konflikte neu auflösen** (siehe [7.4 Konflikte neu auflösen](07_sonstige_funktionen.md#74-konflikte-neu-aufloesen)) behoben werden können.

> **Beispiel: Gruppensicht – Erwachsene Bezirksoberliga vor der Generierung**
>
> Der folgende Screenshot zeigt die Erwachsene Bezirksoberliga (Rastergröße 12, 12 Teams) im Zustand *vor* der Generierung.
> Zu diesem Zeitpunkt waren viele Spielwochen bereits zugeordnet, aber die Schlüsselzahlen noch nicht vergeben:
>
> ![Gruppensicht – Übersicht](../png/052-gruppensicht.png)
>
> Hier sind drei Farben zu erkennen:
> - **Blau**: Teams, deren Verein bereits eine vorgegebene Schlüsselzahl hat (z.B. SV Werder Bremen mit A=10). Die Wunsch-Schlüsselzahlen können berechnet werden, aber die Mannschafts-Schlüsselzahl fehlt noch.
> - **Gelb**: Teams, deren Verein noch keine Schlüsselzahl hat (z.B. Borussia Duesseldorf, BV Borussia Dortmund). Es können weder Wunsch noch Schlüsselzahl angezeigt werden.
> - **Weiß**: 1. FC Saarbrücken-TT I hat keine Spielwoche (Woche = `-`) und somit auch keine Wunsch-Schlüsselzahl.

## 5.3 Zusätzliche Einstellungen für einzelne Teams

Mit einem **Rechtsklick** auf eine Mannschaft in der Tabelle (sowohl in der Vereins- als auch in der Gruppensicht) öffnet sich das Fenster "Zusatz".
Hier können Sie folgende Einstellungen vornehmen:

### Spielwoche festlegen

Im Dropdown-Menü "Woche" können Sie die Spielwoche des Teams auswählen (`-`, `A`, `B`, `X`, `Y`).
Die Einstellung kann genauso über die Vereinssicht auf dem Startbildschirm (Abschnitt 5.1) oder über die manuelle Dateneingabe (Abschnitt [Rechte Seite: Mannschaftstabelle](04_datenimport.md#rechte-seite-mannschaftstabelle)) vorgenommen werden.

### Heim- und Auswärtsspieltage festlegen

Unterhalb der Spielwochenauswahl befindet sich eine Tabelle mit zwei Spalten:

| Spalte | Bedeutung |
|--------|-----------|
| Spieltag | Nummer des Spieltags (1, 2, 3, …) |
| Heim / Auswärts | Dropdown-Menü mit den Optionen `-` (keine Vorgabe), `Heimspiel`, `Auswärtsspiel` oder `Spielfrei` |

Die Anzahl der angezeigten Spieltage wird dynamisch anhand der Rastergröße der Gruppe bestimmt.
Bei einer Gruppe mit Rastergröße 12 werden beispielsweise 11 Spieltage angezeigt, bei Rastergröße 10 entsprechend 9.
Wird die Rastergröße der Gruppe als Doppelrunde gespielt (siehe [7.5 Konfiguration bearbeiten](07_sonstige_funktionen.md#75-konfiguration-bearbeiten)), sind es doppelt so viele Spieltage (Hin- und Rückrunde). In der Standardkonfiguration gilt das für Rastergröße 6: Hier werden 10 statt 5 Spieltage angezeigt.

Mit `Spielfrei` tragen Sie einen Spielfreiwunsch ein: Die Generierung versucht dann, dem Team an diesem Spieltag kein Spiel zuzuweisen, sie garantiert es aber nicht. Feste Heim- und Auswärtsspiele hält die Generierung dagegen in jedem Fall ein. Weder Spielfrei- noch Heim-/Auswärtswünsche werden aus der Terminmeldung übernommen; sie werden ausschließlich hier eingetragen.

Bestätigen Sie Ihre Eingaben mit **OK** oder verwerfen Sie sie mit **Abbrechen**. Mit **OK** übernommene Änderungen können mit **Rückgängig** zurückgenommen werden (siehe [3.4 Rückgängig und Wiederherstellen](03_vorbereitungen.md#34-rueckgaengig-und-wiederherstellen)).

**Hinweis:** Verwenden Sie diese Funktion sparsam, da sie die Schlüsselzahlfindung erheblich erschwert und unter Umständen eine gute Lösung verhindern kann.

> **Ansicht: Fenster „Zusatz"**
>
> Das Fenster „Zusatz" für Hertha BSC Berlin I (Erwachsene 3. Bezirksklasse 1) mit der Spielwochenauswahl oben und der Tabelle für Heim-/Auswärtsvorgaben je Spieltag darunter. Die Anzahl der Spieltage richtet sich nach der Rastergröße der Gruppe (hier 11 Spieltage). Das geöffnete Dropdown-Menü zeigt die Optionen `-`, `Heimspiel`, `Auswärtsspiel` und `Spielfrei`; unterhalb der Tabelle weist das Fenster darauf hin, Heim-/Auswärtsvorgaben sparsam einzusetzen.
>
> ![Fenster „Zusatz" – Zusätzliche Einstellungen für ein Team](../png/053-zusatzvorgaben.png)

## 5.4 Partnerschaften

Eine **Partnerschaft** legt fest, dass Abhängigkeiten zwischen Spielwochen unterschiedlicher Vereine bestehen.
Solche Vorgaben entstehen typischerweise durch gemeinsam genutzte Hallenzeiten oder organisatorische Abhängigkeiten zwischen zwei Vereinen.
Eine Partnerschaft *Verein A in Woche X* = *Verein B in Woche Y* bedeutet, dass Verein A in Woche X dieselbe Schlüsselzahl erhält wie Verein B in Woche Y. Haben die beiden Spielwochen unterschiedliche Referenzraster, erhalten die Vereine stattdessen parallele Schlüsselzahlen (siehe [A.4 Schlüsselzahlen und Spielplan](A_datenmodell.md#a4-schluesselzahlen-und-spielplan)).
Die Generierung hält Partnerschaften in jedem Fall ein.

Die Partnerschaftsfunktion ist in der **Vereinssicht** verfügbar.
Wählen Sie zunächst im Dropdown-Menü „Vereine" den gewünschten Verein aus.
Dadurch wird die Schaltfläche **Partner** aktiviert.
Nach einem Klick darauf öffnet sich das Fenster **Partnerschaften**.

### Aufbau des Fensters

Das Fenster zeigt eine Tabelle mit allen Partnerschaften des ausgewählten Vereins.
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

Klicken Sie auf die Schaltfläche **+ Partnerschaft hinzufügen** am unteren Rand des Fensters.
Eine neue Zeile wird eingefügt, in der der ausgewählte Verein bereits als Verein A eingetragen ist und beide Wochen auf `A` voreingestellt sind.
Wählen Sie den gewünschten Partnerverein im Dropdown-Menü der Spalte „Verein B" aus und passen Sie die Spielwochen bei Bedarf an.

### Partnerschaft entfernen

Klicken Sie in der entsprechenden Zeile auf die Schaltfläche **✕** in der letzten Spalte.
Die Zeile wird sofort entfernt.

### Änderungen speichern

Die Partnerschaften werden automatisch gespeichert, wenn Sie das Fenster **Partnerschaften** schließen. Die Änderungen können anschließend mit **Rückgängig** zurückgenommen werden (siehe [3.4 Rückgängig und Wiederherstellen](03_vorbereitungen.md#34-rueckgaengig-und-wiederherstellen)).

> **Beispiel: Partnerschaft zwischen DJK Franz-Sales-Haus Essen und SV Union Velbert**
>
> DJK Franz-Sales-Haus Essen und SV Union Velbert teilen sich eine Halle, sodass Abhängigkeiten zwischen den Mannschaften beider Vereine berücksichtigt werden müssen.
> In der Vereinssicht wird DJK Franz-Sales-Haus Essen ausgewählt und die Schaltfläche **Partner** angeklickt.
> Das Fenster „Partnerschaften" zeigt daraufhin die folgende Zeile:
>
> | Verein A | Woche | Verein B | Woche | |
> |----------|-------|----------|-------|-|
> | DJK Franz-Sales-Haus Essen | A | SV Union Velbert | B | ✕ |
>
> ![Fenster „Partnerschaften" – DJK Franz-Sales-Haus Essen und SV Union Velbert](../png/054-partnerschaften.png)

---

[← 4. Datenimport](04_datenimport.md) | [Inhaltsverzeichnis](README.md) | [6. Schlüsselzahlen generieren →](06_generierung.md)
