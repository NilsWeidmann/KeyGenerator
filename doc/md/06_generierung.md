[← 5. Startbildschirm](05_startbildschirm.md) | [Inhaltsverzeichnis](README.md) | [7. Sonstige Funktionen →](07_sonstige_funktionen.md)

---

# 6. Schlüsselzahlen generieren

Nachdem alle Daten eingegeben und alle Wünsche der Vereine berücksichtigt worden sind, kann die eigentliche Generierung der Schlüsselzahlen beginnen.

Schlüsselzahlen, die Mannschaften vor der Generierung bereits haben (z.B. aus einer früheren Generierung), bleiben zusammen mit der Spielwoche der Mannschaft als feste Vorgabe erhalten; die Generierung vergibt nur die fehlenden Schlüsselzahlen. Für eine komplett neue Generierung löschen Sie vorher alle Schlüsselzahlen über **Sonstiges** → **Alle Schlüssel löschen** (siehe [7.7 Alle Schlüssel löschen](07_sonstige_funktionen.md#77-alle-schluessel-loeschen)).

**Ziel der Optimierung:** Die Generierung minimiert eine gewichtete Summe aus Konflikten (siehe [6.1 Konflikte beheben](#61-konflikte-beheben)), nicht vorgezogenen internen Begegnungen und nicht erfüllten Spielfrei-Wünschen. Ein Konflikt zählt so viel, wie die Heim-/Auswärtsfolge der Mannschaft an Spieltagen von ihrer nächstgelegenen Wunsch-Schlüsselzahl abweicht, mindestens aber 1 (im 12er-Raster unterscheiden sich z.B. die Schlüsselzahlen 1 und 12 an einem Spieltag, die Schlüsselzahlen 3 und 4 an zwei Spieltagen). Jede nicht vorgezogene interne Begegnung und jeder nicht erfüllte Spielfrei-Wunsch zählt 1. Ein Konflikt mit geringer Abweichung kann daher in Kauf genommen werden, wenn sich dadurch mehrere Spielfrei-Wünsche erfüllen lassen.

Das Kontrollkästchen **Interne Duelle möglichst vorziehen bis Spielwoche:** (unterhalb der Auswahl **Vereinssicht**/**Gruppensicht**) steuert, ob der Optimierungsalgorithmus versucht, Begegnungen zwischen zwei Teams desselben Vereins innerhalb derselben Gruppe in die ersten Spielwochen zu legen. Die Option ist standardmäßig aktiviert. In der Auswahlliste rechts daneben wählen Sie, bis zu welcher Spielwoche das geschehen soll (standardmäßig 3). Angeboten werden die Spielwochen 1 bis zur Anzahl der Spieltage des kleinsten Rasters, in der Standardkonfiguration also 1 bis 5. Ist das Kontrollkästchen nicht aktiviert, ist die Auswahlliste leer und gesperrt, und interne Duelle werden nicht vorgezogen; beim erneuten Aktivieren wird die zuletzt gewählte Spielwoche wieder eingestellt. Die Einstellung wird in der Konfiguration gespeichert (Wochen für interne Duelle, siehe [7.5 Konfiguration bearbeiten](07_sonstige_funktionen.md#75-konfiguration-bearbeiten)) und gilt daher auch beim nächsten Programmstart.

1. Klicken Sie im Startbildschirm auf den Button **Generieren**.
2. Es erscheint das Fenster "Bitte Warten" mit einem Fortschrittsbalken, der verbleibenden Zeit sowie den laufend aktualisierten Kennzahlen der bisher besten Lösung. Angezeigt werden die Anzahl der **Konflikte** (also der Konflikte, die anschließend aufzulösen sind, siehe [6.1 Konflikte beheben](#61-konflikte-beheben)), die **Abweichungen bei Heim-/Auswärtsspielen** (die Summe der Spieltage, an denen die Heim-/Auswärtsfolge der Teams mit Konflikt von ihrer Wunsch-Schlüsselzahl abweicht), die vorgezogenen **internen Begegnungen** (x von y, sofern möglich) sowie die **nicht erfüllten Spielfrei-Wünsche** (x von y, sofern vorhanden).
3. Vor der Generierung wird automatisch eine Sicherheitskopie des aktuellen Standes angelegt, die Sie bei Bedarf später wiederherstellen können (siehe [7.1 Backup laden](07_sonstige_funktionen.md#71-backup-laden)).
4. Sie können die Generierung jederzeit über den Button **Abbrechen** vorzeitig beenden. Die Anwendung übernimmt dann die bis dahin beste gefundene Lösung und fährt wie nach einer regulär beendeten Generierung fort (gegebenenfalls mit der Konfliktauflösung). Wurde bis dahin noch keine Lösung gefunden, erscheint die Meldung "Es konnten keine Schlüsselzahlen ermittelt werden!", und der bisherige Stand bleibt erhalten.

> **Ansicht: Fenster „Bitte Warten"**
>
> Das Fenster „Bitte Warten" während einer Generierung: verbleibende Zeit, Fortschrittsbalken und die Kennzahlen der bisher besten Lösung.
>
> ![Fenster „Bitte Warten" während der Generierung](../png/062-bitte-warten.png)

**Hinweis:** Vor der Generierung wird eine Plausibilitätsprüfung durchgeführt.
Wenn widersprüchliche Vorgaben erkannt werden (z.B. inkonsistente Spieltagsvorgaben für Teams desselben Vereins in derselben Spielwoche), erscheint eine Fehlermeldung.

## 6.1 Konflikte beheben

Nach Ablauf der Laufzeit oder wenn die optimale Lösung gefunden wurde, erscheint das Fenster "Alternativen", falls Konflikte aufgetreten sind (was der Normalfall sein sollte). Bleiben keine aufzulösenden Konflikte, wird die Generierung direkt abgeschlossen (siehe [6.2 Abschluss der Generierung](#62-abschluss-der-generierung)).
Da jede Schlüsselzahl in einer Gruppe nur einmal vergeben wird, kann nicht jedes Team immer seine Wunsch-Schlüsselzahl erhalten. Ein Konflikt liegt vor, wenn die zugewiesene Schlüsselzahl eines Teams nicht zu seinen Wunsch-Schlüsselzahlen gehört. Zu einem Konflikt gehören alle Teams der Gruppe, die dieselbe Wunsch-Schlüsselzahl beanspruchen, sowie das Team, das diese Schlüsselzahl derzeit hat. Haben zwei Konflikte derselben Gruppe eine Mannschaft gemeinsam oder bieten sie in ihren Dropdown-Menüs eine gemeinsame Schlüsselzahl an, werden sie zu einem Konflikt zusammengefasst, sodass Sie die Mannschaften, die um dieselben Schlüsselzahlen konkurrieren, gemeinsam bearbeiten. Ein zusammengefasster Konflikt wird unter der Wunsch-Schlüsselzahl des ersten der beteiligten Konflikte aufgeführt.

Ein Konflikt, an dem nur eine einzige Mannschaft beteiligt ist, wird nicht angezeigt, wenn ihre Schlüsselzahl in der Gruppe nur einmal vergeben und zur Vereins-Schlüsselzahl ähnlich ist (beim erneuten Auflösen über **Konflikte neu auflösen** muss sie außerdem die Heim-/Auswärtsvorgaben und Spielfrei-Tage der Mannschaft erfüllen): Keine andere Mannschaft konkurriert dann um ihre Wunsch-Schlüsselzahl, es gibt also nichts aufzulösen. Die Mannschaft bleibt in der Gruppensicht orange markiert, zählt aber nicht als Konflikt – weder im Fenster „Bitte Warten" noch in der Erfolgsmeldung noch in `Log.csv`. Ihre Abweichung geht aber weiterhin in die **Abweichungen bei Heim-/Auswärtsspielen** ein.

Das Fenster zeigt folgende Informationen:

- **Konflikt**: Dropdown-Menü zur Auswahl des zu bearbeitenden Konflikts. Ein unvollständiger Konflikt – eine Mannschaft hat keine Schlüsselzahl, oder zwei Mannschaften haben dieselbe – ist mit **!** markiert.
- **Gruppe**: Die betroffene Gruppe.
- **Tabelle der Mannschaften**: Alle betroffenen Mannschaften des Konflikts, je Zeile mit folgenden Spalten:
  - **Team**: Name der Mannschaft.
  - **Wunsch**: Die eigentlich gewünschten Schlüsselzahlen der Mannschaft.
  - **Schlüssel**: Dropdown-Menü, über das Sie der Mannschaft eine andere Schlüsselzahl zuweisen können.

Zur Auswahl stehen die ursprünglich gewünschte Schlüsselzahl sowie bis zu zwei ähnliche Schlüsselzahlen, die noch frei sind und zu den Heim-/Auswärtsvorgaben der Mannschaft passen. Die aktuell zugewiesene Schlüsselzahl bleibt ebenfalls auswählbar, sofern sie gewünscht oder ähnlich ist – das gilt auch, wenn mehrere Konflikte zusammengefasst wurden. Angeboten werden nur die gewünschte und dazu ähnliche Schlüsselzahlen, damit jede Mannschaft wie bei der Generierung eine gewünschte oder ähnliche Schlüsselzahl behält. Nach einer Generierung sind darunter immer mindestens so viele Schlüsselzahlen, wie Mannschaften am Konflikt beteiligt sind, sodass jede Mannschaft eine eigene Schlüsselzahl erhalten kann; reichen die zwei ähnlichen Schlüsselzahlen dafür nicht aus, werden weitere freie ähnliche Schlüsselzahlen angeboten. Außerdem enthält jedes Dropdown-Menü den Eintrag **–** (keine Schlüsselzahl).

Eine Schlüsselzahl ist in der Konfliktauflösung nie an zwei Mannschaften einer Gruppe vergeben:
- Beim Öffnen erhält eine Mannschaft **–**, wenn ihre Schlüsselzahl ihr nicht angeboten wird oder eine andere Mannschaft des Konflikts dieselbe Schlüsselzahl hat. Eine doppelt vergebene Schlüsselzahl behält dabei die Mannschaft, die sie wünscht (sonst die erste).
- Wählen Sie für eine Mannschaft eine Schlüsselzahl, die eine andere Mannschaft des Konflikts hat, verliert diese ihre Schlüsselzahl und zeigt **–**. Wählen Sie für sie anschließend eine andere Schlüsselzahl.

**Vorschlag:** Über den Button **Vorschlag** können Sie einen automatischen Lösungsvorschlag generieren lassen, der alle Konflikte nach einem festen Verfahren auflöst (bei gleichen Daten ergibt sich stets derselbe Vorschlag). Dabei erhalten möglichst viele Mannschaften eine Schlüsselzahl und davon möglichst viele eine gewünschte; eine Schlüsselzahl wird nie doppelt vergeben. Vorher erscheint ein Warnhinweis: Dies sollten Sie im Interesse der betroffenen Vereine nur zu Testzwecken tun, und nicht zur Ermittlung der finalen Schlüsselzahlen!

> **Ansicht: Fenster „Alternativen" – Konflikte beheben**
>
> Das Fenster zur manuellen Konfliktauflösung: Über das Dropdown-Menü „Konflikt" wird der zu bearbeitende Konflikt ausgewählt. Für jede betroffene Mannschaft stehen die Wunsch-Schlüsselzahl und ähnliche freie Schlüsselzahlen als Alternative zur Auswahl.
>
> ![Fenster „Alternativen" – Konflikte beheben](../png/061-konflikte-aufloesen.png)

Klicken Sie auf **OK**, nachdem Sie jeden Konflikt gelöst haben. Solange ein Konflikt unvollständig (mit **!** markiert) ist, ist **OK** deaktiviert.
Falls eine Schlüsselzahl in einer Gruppe noch mehrfach vergeben ist (auch an eine Mannschaft außerhalb des Konflikts), für eine Mannschaft keine Schlüsselzahl vergeben wurde oder eine Mannschaft eine Schlüsselzahl hat, die weder die gewünschte noch eine ähnliche ist, erscheint eine entsprechende Fehlermeldung, und das Fenster bleibt geöffnet, damit Sie die Konflikte in einem weiteren Durchgang lösen können.
Sie können die Konfliktauflösung beenden, indem Sie auf den Button **Abbrechen** klicken oder das Fenster schließen und die Sicherheitsabfrage bestätigen.
Die verbliebenen Konflikte können zu einem späteren Zeitpunkt über **Sonstiges** → **Konflikte neu auflösen** (siehe [7.4 Konflikte neu auflösen](07_sonstige_funktionen.md#74-konflikte-neu-aufloesen)) aufgelöst werden.

## 6.2 Abschluss der Generierung

Nachdem alle Konflikte behoben wurden, wird die Zuweisung der Schlüsselzahlen abgeschlossen.
In diesem Schritt werden die noch freien Schlüsselzahlen an die verbleibenden Mannschaften ohne Spielwochenvorgaben zugewiesen, und die Heim- und Auswärtsspiele jeder Gruppe werden ausgeglichen (siehe [Heim- und Auswärtsspiele ausgleichen](#heim-und-auswaertsspiele-ausgleichen)).
Anschließend erscheint eine Erfolgsmeldung ("Die Schlüsselzahlen wurden erfolgreich generiert!"), deren zweite Zeile das Ergebnis des Ausgleichs nennt, z.B. „Heim-/Auswärtsspiele ausgeglichen: Summe der Abweichungen 14 → 6."

Falls die Generierung nicht erfolgreich war, erscheint die Meldung "Es konnten keine Schlüsselzahlen ermittelt werden!". Dies kann folgende Ursachen haben:
- Widersprüchliche Vorgaben (z.B. unvereinbare Heim-/Auswärtsspielvorgaben).
- Nicht ausreichende Laufzeit – erhöhen Sie die maximale Laufzeit und versuchen Sie es erneut.
- Zu viele feste Vorgaben, die eine Lösung unmöglich machen.

Eine Liste mit häufigen Fehlerquellen und deren Auflösung finden Sie in Abschnitt [9. Fehlerbehebung](09_fehlerbehebung.md).

### Heim- und Auswärtsspiele ausgleichen

Ist eine Gruppe nicht voll besetzt, bleiben Schlüsselzahlen unbesetzt. Ein Spiel gegen eine unbesetzte Schlüsselzahl findet nicht statt – die Mannschaft ist an diesem Spieltag spielfrei. Je nachdem, welche Schlüsselzahlen besetzt sind, haben die Mannschaften der Gruppe daher unterschiedlich viele Heim- und Auswärtsspiele. Bei Mannschaften ohne Spielwoche spielt es für die Wünsche der Vereine keine Rolle, welche Schlüsselzahl sie erhalten; diese Freiheit nutzt der Ausgleich:

- Die Schlüsselzahlen der Mannschaften ohne Spielwoche und die unbesetzten Schlüsselzahlen der Gruppe werden so auf die Mannschaften ohne Spielwoche verteilt, dass die Summe der Abweichungen |Heim − Auswärts| über alle Mannschaften der Gruppe möglichst klein wird. Gezählt werden nur Spiele gegen besetzte Schlüsselzahlen.
- Mannschaften mit Spielwoche behalten ihre Schlüsselzahl.
- Jede Mannschaft ohne Spielwoche erhält eine Schlüsselzahl, die ihre Heim-/Auswärtsvorgaben und Spielfrei-Wünsche erfüllt; ein bereits erfüllter Spielfrei-Wunsch einer Mannschaft mit Spielwoche bleibt erfüllt.
- Unter mehreren gleich guten Verteilungen wird diejenige gewählt, die die wenigsten Schlüsselzahlen ändert. Lässt sich keine Verteilung finden, die alle Vorgaben erfüllt, bleibt die Gruppe unverändert.

Der Ausgleich läuft nach jeder Generierung einmal automatisch für alle Gruppen: direkt nach einer Generierung ohne aufzulösende Konflikte, sonst nach dem Abschluss der darauf folgenden Konfliktauflösung. Gruppen, die noch nicht ausgeglichen werden können (offene Konflikte oder Mannschaften mit Spielwoche ohne Schlüsselzahl, siehe unten), werden dabei übersprungen. Er gehört zur Generierung und kann nicht separat rückgängig gemacht werden. **Konflikte neu auflösen** (siehe [7.4](07_sonstige_funktionen.md#74-konflikte-neu-aufloesen)) gleicht nicht erneut aus.

Für eine einzelne Gruppe können Sie den Ausgleich jederzeit über den Button **Heim/Auswärts ausgleichen** in der Gruppensicht starten (siehe [5.2 Gruppensicht](05_startbildschirm.md#52-gruppensicht)), z.B. nachdem Sie Schlüsselzahlen von Hand geändert haben. Er wirkt nur auf die ausgewählte Gruppe und kann rückgängig gemacht werden. Abgelehnt wird er, ohne etwas zu ändern,
- solange die Gruppe offene Konflikte hat (eine Schlüsselzahl ist doppelt vergeben, oder eine Mannschaft mit Spielwoche hat eine Schlüsselzahl, die weder gewünscht noch ähnlich ist): „Lösen Sie zuerst alle Konflikte, bevor Sie Heim- und Auswärtsspiele ausgleichen." Eine Mannschaft, die nach einem unvermeidbaren Konflikt eine ähnliche Schlüsselzahl behalten hat, gilt dabei als gelöst;
- solange eine Mannschaft mit Spielwoche noch keine Schlüsselzahl hat: „Vergeben Sie zuerst allen Teams mit Woche eine Schlüsselzahl, bevor Sie Heim- und Auswärtsspiele ausgleichen."

Die Meldung nach dem Ausgleich lautet „Heim-/Auswärtsspiele ausgeglichen: Summe der Abweichungen x → y.", wenn Schlüsselzahlen geändert wurden, sonst „Die Heim-/Auswärtsspiele sind bereits bestmöglich ausgeglichen (Summe der Abweichungen: x)." Lässt sich die Gruppe nicht ausgleichen, nennt die Meldung die Gruppe und dass ihre Schlüsselzahlen unverändert bleiben.

## 6.3 Kontrolle und Übergabe

Nach der Generierung empfiehlt es sich, die Ergebnisse in der **Gruppensicht** (siehe [5.2 Gruppensicht](05_startbildschirm.md#52-gruppensicht)) zu kontrollieren.
Da nun alle Teams eine Schlüsselzahl haben sollten, sind alle Zeilen grün, orange (im Konfliktfall oder wenn eine Mannschaft ohne Spielwoche ihre Heim-/Auswärtsvorgaben nicht erfüllt bekommt; nicht erfüllte Spielfreiwünsche färben nicht orange) oder weiß (bei Mannschaften ohne Spielwoche und ohne Vorgaben) eingefärbt.
Mithilfe dieser Übersicht können Sie die Schlüsselzahlen in Click-TT oder in ein sonstiges Verwaltungssystem übertragen.

> **Beispiel: Gruppensicht – Erwachsene Bezirksoberliga nach der Generierung**
>
> Nach der Generierung hat jedes Team eine Schlüsselzahl erhalten.
> Alle Zeilen sind nun **grün** (oder **orange**, falls Konflikte auftreten, bzw. **weiß** bei Mannschaften ohne Spielwoche und ohne Vorgaben):
>
> ![Gruppensicht nach der Generierung](../png/063-gruppensicht-nach-generierung.png)
>
> Alle 12 Schlüsselzahlen (1–12) sind genau einmal vergeben – es gibt keine Konflikte.
> Die Spalte "Wunsch" zeigt die aus der Vereins-Schlüsselzahl abgeleiteten Wunschzahlen.
> Beim 1. FC Saarbrücken-TT I ist kein Wunsch eingetragen, da der Verein keine vorgegebene Schlüsselzahl und auch keine Spielwoche hatte – die Zeile ist daher weiß, und die Zahl 6 wurde frei zugewiesen. Als Mannschaft ohne Spielwoche hat sie in der Spalte "Schlüssel" ein Dropdown-Menü, über das ihr eine andere freie Schlüsselzahl zugewiesen werden kann; die Spalte "Heim/Auswärts" zeigt für jede Mannschaft die Anzahl ihrer Heim- und Auswärtsspiele (siehe [5.2 Gruppensicht](05_startbildschirm.md#nach-der-generierung-schluesselzahlen-aendern-und-heimauswaerts)).

> **Beispiel: Gruppensicht 1. Bezirksliga 3 Erwachsene nach der Generierung**
>
> Die 1. Bezirksliga 3 enthält nach der Generierung einen aufgelösten Konflikt: Die orange markierte Zeile kennzeichnet ein Team, bei dem die zugewiesene Schlüsselzahl von der Wunsch-Schlüsselzahl abweicht. Im Vorfeld wurde ein Konflikt zwischen SV Werder Bremen IV und TTS Borsum II dahingehend aufgelöst, dass Bremen die Schlüsselzahl 4, und Borsum die ähnliche Schlüsselzahl 5 zugewiesen wurde (Abschnitt 6.1 Konflikte beheben).
>
> ![Gruppensicht mit Konflikt (orange markierte Zeilen)](../png/063-gruppensicht-mit-konflikt.png)

> **Beispiel: Vereinssicht – Vergabe von parallelen und gegenläufigen Schlüsselzahlen**
>
> Der folgende Screenshot zeigt die ermittelten Schlüsselzahlen für die Mannschaften von Borussia Duesseldorf.
> Durch die Generierung wurden die Vereins-Schlüsselzahlen **A=5, B=11, X=6, Y=1** ermittelt. Die Dropdown-Menüs A, B, X und Y sind nach der Generierung gesperrt:
>
> ![Vereinssicht nach der Generierung](../png/063-vereinssicht-nach-generierung.png)
>
> An diesem Beispiel lassen sich mehrere Aspekte ablesen:
> - Alle Erwachsenen-Teams in Woche A erhalten Schlüsselzahl **5** (die Vereins-Schlüsselzahl für Spielwoche A). Die Damen-Mannschaft spielt ebenfalls in Woche A, aber in einer Gruppe mit Rastergröße 10, und erhält daher die *parallele* Schlüsselzahl – hier zufällig ebenfalls **5**.
> - Alle Teams in Woche B erhalten Schlüsselzahl **11** – die gegenläufige Zahl zu 5 im 12er-Raster.
> - Alle Teams in Woche X erhalten Schlüsselzahl **6** (Vereins-Schlüsselzahl für Spielwoche X im 10er-Raster).
> - Alle Teams in Woche Y erhalten Schlüsselzahl **1** – die gegenläufige Zahl zu 6 im 10er-Raster.
> - **Ausnahme**: Borussia Duesseldorf I in der Jugend 13 hat Schlüsselzahl **5** statt 6, obwohl es in Woche X spielt. Das liegt daran, dass zwei Teams desselben Vereins in derselben Gruppe spielen und daher nicht dieselbe Schlüsselzahl erhalten können. Die Zahl 5 ist im 10er-Raster eine *ähnliche* Schlüsselzahl zu 6.
> - Die Spalte "Heim/Auswärts" zeigt für jede Mannschaft die Anzahl ihrer Heim- und Auswärtsspiele.



Zusätzlich können Sie die Ergebnisse über das Menü **Sonstiges** → **Ergebnisse exportieren** als CSV-Datei abspeichern (siehe [7.2 Ergebnisse exportieren](07_sonstige_funktionen.md#72-ergebnisse-exportieren)).

---

[← 5. Startbildschirm](05_startbildschirm.md) | [Inhaltsverzeichnis](README.md) | [7. Sonstige Funktionen →](07_sonstige_funktionen.md)
