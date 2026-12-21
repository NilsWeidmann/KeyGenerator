[← 5. Übersicht](05_startbildschirm.md) | [Inhaltsverzeichnis](README.md) | [7. Sonstige Funktionen →](07_sonstige_funktionen.md)

---

# 6. Schlüsselzahlen generieren

Nachdem alle Daten eingegeben und alle Wünsche der Vereine berücksichtigt worden sind, kann die eigentliche Generierung der Schlüsselzahlen beginnen.

Schlüsselzahlen, die Mannschaften vor der Generierung bereits haben (z.B. aus einer früheren Generierung), bleiben zusammen mit der Spielwoche der Mannschaft als feste Vorgabe erhalten; die Generierung vergibt nur die fehlenden Schlüsselzahlen. Für eine komplett neue Generierung löschen Sie vorher alle Schlüsselzahlen über die Schaltfläche **Schlüssel löschen** in der [Übersicht](05_startbildschirm.md).

**Ziel der Optimierung:** Die Generierung minimiert eine gewichtete Summe aus Konflikten (siehe [6.1 Konflikte beheben](#61-konflikte-beheben)), nicht vorgezogenen internen Begegnungen und nicht erfüllten Spielfrei-Wünschen. Ein Konflikt zählt so viel, wie die Heim-/Auswärtsfolge der Mannschaft an Spieltagen von ihrer nächstgelegenen Wunsch-Schlüsselzahl abweicht, mindestens aber 1 (im 12er-Raster unterscheiden sich z.B. die Schlüsselzahlen 1 und 12 an einem Spieltag, die Schlüsselzahlen 3 und 4 an zwei Spieltagen). Jede nicht vorgezogene interne Begegnung und jeder nicht erfüllte Spielfrei-Wunsch zählt 1. Ein Konflikt mit geringer Abweichung kann daher in Kauf genommen werden, wenn sich dadurch mehrere Spielfrei-Wünsche erfüllen lassen.

1. Klicken Sie in der [Übersicht](05_startbildschirm.md) auf den Button **Generieren**.
2. Vor der Generierung wird automatisch eine Sicherheitskopie des aktuellen Standes angelegt, die Sie bei Bedarf später wiederherstellen können (siehe [7.1 Backup laden](07_sonstige_funktionen.md#71-backup-laden)).
3. Die Anwendung wechselt auf die Seite **Optimierung**, die einen Fortschrittsbalken, den aktuellen Status sowie die laufend aktualisierten Kennzahlen der bisher besten Lösung anzeigt. Angezeigt werden die Anzahl der **Konflikte** (also der Konflikte, die anschließend aufzulösen sind, siehe [6.1 Konflikte beheben](#61-konflikte-beheben)), die **Abweichungen bei Heim-/Auswärtsspielen** (die Summe der Spieltage, an denen die Heim-/Auswärtsfolge der Teams mit Konflikt von ihrer Wunsch-Schlüsselzahl abweicht), die vorgezogenen **internen Begegnungen** (x von y, sofern möglich) sowie die **nicht erfüllten Spielfrei-Wünsche** (x von y, sofern vorhanden).
4. Sie können die Generierung jederzeit über den Button **Abbrechen** vorzeitig beenden. Die Anwendung übernimmt dann die bis dahin beste gefundene Lösung und fährt wie nach einer regulär beendeten Generierung fort (gegebenenfalls mit der Konfliktauflösung). Wurde bis dahin noch keine Lösung gefunden, erscheint die Meldung "Es konnten keine Schlüsselzahlen ermittelt werden!", und der bisherige Stand bleibt erhalten.

> **Ansicht: Seite „Optimierung"**
>
> Die Seite „Optimierung" während einer Generierung: Fortschrittsbalken, Status **Läuft** und die Kennzahlen der bisher besten Lösung.
>
> ![Seite „Optimierung" während der Generierung](../png/062-optimierung.png)

Nach Abschluss der Optimierung geht es automatisch weiter:
- Liegen **keine aufzulösenden Konflikte** vor, kehrt die Anwendung sofort zur **Übersicht** zurück; die Heim- und Auswärtsspiele wurden dann bereits ausgeglichen (siehe [6.3 Abschluss der Generierung](#63-abschluss-der-generierung)).
- Liegen aufzulösende **Konflikte** vor, öffnet sich automatisch die Seite **Konflikte auflösen** (siehe [6.1 Konflikte beheben](#61-konflikte-beheben)). Voraussetzung dafür ist, dass jede Mannschaft eine Schlüsselzahl erhalten hat; andernfalls bleibt die Seite **Optimierung** geöffnet und bietet die Buttons **Konflikte auflösen →** und **Zurück zur Übersicht** an.

**Hinweis:** Vor der Generierung wird eine Plausibilitätsprüfung durchgeführt.
Wenn widersprüchliche Vorgaben erkannt werden (z.B. inkonsistente Spieltagsvorgaben für Teams desselben Vereins in derselben Spielwoche), erscheint eine Fehlermeldung.

## 6.1 Konflikte beheben

Nach Abschluss der Optimierung wechselt die Anwendung automatisch auf die Seite **Konflikte auflösen**, falls Konflikte aufgetreten sind (was der Normalfall sein sollte).
Da jede Schlüsselzahl in einer Gruppe nur einmal vergeben wird, kann nicht jedes Team immer seine Wunsch-Schlüsselzahl erhalten. Ein Konflikt liegt vor, wenn die zugewiesene Schlüsselzahl eines Teams nicht zu seinen Wunsch-Schlüsselzahlen gehört. Zu einem Konflikt gehören alle Teams der Gruppe, die dieselbe Wunsch-Schlüsselzahl beanspruchen, sowie das Team, das diese Schlüsselzahl derzeit hat. Haben zwei Konflikte derselben Gruppe eine Mannschaft gemeinsam oder bieten sie in ihren Dropdown-Menüs eine gemeinsame Schlüsselzahl an, werden sie zu einem Konflikt zusammengefasst, sodass Sie die Mannschaften, die um dieselben Schlüsselzahlen konkurrieren, gemeinsam bearbeiten. Ein zusammengefasster Konflikt wird unter der Wunsch-Schlüsselzahl des ersten der beteiligten Konflikte aufgeführt.

Ein Konflikt, an dem nur eine einzige Mannschaft beteiligt ist, wird nicht angezeigt, wenn ihre Schlüsselzahl in der Gruppe nur einmal vergeben und zur Vereins-Schlüsselzahl ähnlich ist (beim erneuten Auflösen über den Link **Konflikte auflösen** muss sie außerdem die Heim-/Auswärtsvorgaben und Spielfrei-Tage der Mannschaft erfüllen): Keine andere Mannschaft konkurriert dann um ihre Wunsch-Schlüsselzahl, es gibt also nichts aufzulösen. Die Mannschaft bleibt in der Gruppenansicht orange markiert, zählt aber nicht als Konflikt – weder auf der Seite **Optimierung** noch in `Log.csv`. Ihre Abweichung geht aber weiterhin in die **Abweichungen bei Heim-/Auswärtsspielen** ein. Bleiben nur solche Konflikte, geht es nach der Optimierung direkt zur Übersicht.

Am oberen Rand der Seite wird die Anzahl der gefundenen Konflikte angezeigt.
Darunter befinden sich die Schaltflächen **Vorschlag** und **Anwenden & zur Übersicht**.

Die Seite ist in zwei Bereiche unterteilt:
- **Linke Spalte**: Liste aller Konflikte, gegliedert nach Gruppe und Wunsch-Schlüsselzahl. Jeder Eintrag zeigt den Gruppennamen und die betroffene Wunsch-Schlüsselzahl. Ein unvollständiger Konflikt – eine Mannschaft hat keine Schlüsselzahl, oder zwei Mannschaften haben dieselbe – ist mit einem gelben **!** markiert.
- **Rechter Bereich**: Für den ausgewählten Konflikt werden die betroffenen Mannschaften in einer Tabelle angezeigt:

| Spalte | Bedeutung |
|--------|-----------|
| Team | Name der Mannschaft |
| Wunsch | Die eigentlich gewünschte Schlüsselzahl der Mannschaft |
| Schlüssel | Dropdown-Menü, über das Sie der Mannschaft eine andere Schlüsselzahl zuweisen können |

Zur Auswahl stehen die ursprünglich gewünschte Schlüsselzahl sowie bis zu zwei ähnliche Schlüsselzahlen, die noch frei sind und zu den Heim-/Auswärtsvorgaben der Mannschaft passen. Die aktuell zugewiesene Schlüsselzahl bleibt ebenfalls auswählbar, sofern sie gewünscht oder ähnlich ist – das gilt auch, wenn mehrere Konflikte zusammengefasst wurden. Angeboten werden nur die gewünschte und dazu ähnliche Schlüsselzahlen, damit jede Mannschaft wie bei der Generierung eine gewünschte oder ähnliche Schlüsselzahl behält. Nach einer Generierung sind darunter immer mindestens so viele Schlüsselzahlen, wie Mannschaften am Konflikt beteiligt sind, sodass jede Mannschaft eine eigene Schlüsselzahl erhalten kann; reichen die zwei ähnlichen Schlüsselzahlen dafür nicht aus, werden weitere freie ähnliche Schlüsselzahlen angeboten. Außerdem enthält jedes Dropdown-Menü den Eintrag **–** (keine Schlüsselzahl).

Eine Schlüsselzahl ist in der Konfliktauflösung nie an zwei Mannschaften einer Gruppe vergeben:
- Beim Öffnen erhält eine Mannschaft **–**, wenn ihre Schlüsselzahl ihr nicht angeboten wird oder eine andere Mannschaft des Konflikts dieselbe Schlüsselzahl hat. Eine doppelt vergebene Schlüsselzahl behält dabei die Mannschaft, die sie wünscht (sonst die erste).
- Wählen Sie für eine Mannschaft eine Schlüsselzahl, die eine andere Mannschaft des Konflikts hat, verliert diese ihre Schlüsselzahl und zeigt **–**. Wählen Sie für sie anschließend eine andere Schlüsselzahl.

**Vorschlag:** Über den Button **Vorschlag** können Sie einen automatischen Lösungsvorschlag generieren lassen, der alle Konflikte nach einem festen Verfahren auflöst (bei gleichen Daten ergibt sich stets derselbe Vorschlag). Dabei erhalten möglichst viele Mannschaften eine Schlüsselzahl und davon möglichst viele eine gewünschte; eine Schlüsselzahl wird nie doppelt vergeben. Vorher erscheint ein Warnhinweis: Dies sollten Sie im Interesse der betroffenen Vereine nur zu Testzwecken tun, und nicht zur Ermittlung der finalen Schlüsselzahlen!

> **Ansicht: Seite „Konflikte auflösen"**
>
> Die Seite zur manuellen Konfliktauflösung: Links die Liste der Konflikte, rechts die betroffenen Mannschaften des ausgewählten Konflikts. Für jede betroffene Mannschaft stehen die Wunsch-Schlüsselzahl und ähnliche freie Schlüsselzahlen als Alternative zur Auswahl.
>
> ![Seite „Konflikte auflösen"](../png/061-konflikte-aufloesen.png)

Klicken Sie auf **Anwenden & zur Übersicht**, nachdem Sie jeden Konflikt gelöst haben. Solange ein Konflikt unvollständig (mit **!** markiert) ist, ist die Schaltfläche deaktiviert.
Falls eine Schlüsselzahl in einer Gruppe noch mehrfach vergeben ist (auch an eine Mannschaft außerhalb des Konflikts), für eine Mannschaft keine Schlüsselzahl vergeben wurde oder eine Mannschaft eine Schlüsselzahl hat, die weder die gewünschte noch eine ähnliche ist, erscheint eine entsprechende Fehlermeldung, und die Seite bleibt geöffnet.
Sie können die Konfliktauflösung abbrechen, indem Sie über die Seitenleiste zur Übersicht navigieren.
Die verbliebenen Konflikte können zu einem späteren Zeitpunkt über den Link **Konflikte auflösen** in der Seitenleiste erneut aufgelöst werden (siehe [6.2 Konflikte auflösen](#62-konflikte-aufloesen)).

## 6.2 Konflikte auflösen

Nach dem Abschluss einer Generierung erscheint in der Seitenleiste der Link **Konflikte auflösen**.
Über diesen Link gelangen Sie jederzeit zurück auf die Seite zur Konfliktauflösung, um Konflikte erneut zu bearbeiten.
Dabei werden zusätzlich Konflikte erkannt, die sich aus Spielplan-Einschränkungen ergeben (Heim-/Auswärtsspielvorgaben sowie Spielfreiwünsche); bestehende Schlüsselzahlzuweisungen bleiben erhalten. Die Konflikte werden stets aus dem aktuellen Datenstand ermittelt.

Der Link bleibt sichtbar, bis ein Backup geladen oder ein neuer Datenimport durchgeführt wird. Er ist nur aktiviert, wenn jede Mannschaft eine Schlüsselzahl hat; dasselbe gilt für die Schaltfläche **Konflikte auflösen →** auf der Seite **Optimierung**.
Anders als nach einer Generierung werden die Heim- und Auswärtsspiele nach dem erneuten Auflösen nicht automatisch ausgeglichen; nutzen Sie dafür bei Bedarf die Schaltfläche **Heim/Auswärts ausgleichen** in der Gruppenansicht (siehe [Heim- und Auswärtsspiele ausgleichen](#heim-und-auswaertsspiele-ausgleichen)).

## 6.3 Abschluss der Generierung

Nachdem alle Konflikte behoben wurden, wird die Zuweisung der Schlüsselzahlen abgeschlossen.
In diesem Schritt werden die noch freien Schlüsselzahlen an die verbleibenden Mannschaften ohne Spielwochenvorgaben zugewiesen, und die Heim- und Auswärtsspiele jeder Gruppe werden ausgeglichen (siehe [Heim- und Auswärtsspiele ausgleichen](#heim-und-auswaertsspiele-ausgleichen)).
Anschließend kehrt die Anwendung zur Übersicht zurück. Ein blauer Hinweis im oberen Bereich der Übersicht nennt das Ergebnis des Ausgleichs, z.B. „Heim-/Auswärtsspiele ausgeglichen: Summe der Abweichungen 14 → 6."

Falls die Generierung nicht erfolgreich war, erscheint die Meldung "Es konnten keine Schlüsselzahlen ermittelt werden!". Dies kann folgende Ursachen haben:
- Widersprüchliche Vorgaben (z.B. unvereinbare Heim-/Auswärtsspielvorgaben).
- Nicht ausreichende Laufzeit – versuchen Sie es erneut.
- Zu viele feste Vorgaben, die eine Lösung unmöglich machen.

Eine Liste mit häufigen Fehlerquellen und deren Auflösung finden Sie in Abschnitt [9. Fehlerbehebung](09_fehlerbehebung.md).

### Heim- und Auswärtsspiele ausgleichen

Ist eine Gruppe nicht voll besetzt, bleiben Schlüsselzahlen unbesetzt. Ein Spiel gegen eine unbesetzte Schlüsselzahl findet nicht statt – die Mannschaft ist an diesem Spieltag spielfrei. Je nachdem, welche Schlüsselzahlen besetzt sind, haben die Mannschaften der Gruppe daher unterschiedlich viele Heim- und Auswärtsspiele (Spalte **Heim/Auswärts** in der Übersicht, siehe [5.2 Gruppenansicht](05_startbildschirm.md#nach-der-generierung-schluesselzahlen-aendern-und-heimauswaerts)). Bei Mannschaften ohne Spielwoche spielt es für die Wünsche der Vereine keine Rolle, welche Schlüsselzahl sie erhalten; diese Freiheit nutzt der Ausgleich:

- Die Schlüsselzahlen der Mannschaften ohne Spielwoche und die unbesetzten Schlüsselzahlen der Gruppe werden so auf die Mannschaften ohne Spielwoche verteilt, dass die Summe der Abweichungen |Heim − Auswärts| über alle Mannschaften der Gruppe möglichst klein wird. Gezählt werden nur Spiele gegen besetzte Schlüsselzahlen.
- Mannschaften mit Spielwoche behalten ihre Schlüsselzahl.
- Jede Mannschaft ohne Spielwoche erhält eine Schlüsselzahl, die ihre Heim-/Auswärtsvorgaben und Spielfrei-Wünsche erfüllt; ein bereits erfüllter Spielfrei-Wunsch einer Mannschaft mit Spielwoche bleibt erfüllt.
- Unter mehreren gleich guten Verteilungen wird diejenige gewählt, die die wenigsten Schlüsselzahlen ändert. Lässt sich keine Verteilung finden, die alle Vorgaben erfüllt, bleibt die Gruppe unverändert.

Der Ausgleich läuft nach jeder Generierung einmal automatisch für alle Gruppen: direkt nach einer Generierung ohne aufzulösende Konflikte, sonst nach dem Abschluss der darauf folgenden Konfliktauflösung (**Anwenden & zur Übersicht**). Gruppen, die noch nicht ausgeglichen werden können (offene Konflikte oder Mannschaften mit Spielwoche ohne Schlüsselzahl, siehe unten), werden dabei übersprungen. Er gehört zur Generierung und kann nicht separat rückgängig gemacht werden. Erneutes Auflösen über den Link **Konflikte auflösen** (siehe [6.2](#62-konflikte-aufloesen)) gleicht nicht erneut aus.

Für eine einzelne Gruppe können Sie den Ausgleich jederzeit über die Schaltfläche **Heim/Auswärts ausgleichen** in der Gruppenansicht starten (siehe [5.2 Gruppenansicht](05_startbildschirm.md#52-gruppenansicht)), z.B. nachdem Sie Schlüsselzahlen von Hand geändert haben. Er wirkt nur auf die ausgewählte Gruppe und kann rückgängig gemacht werden. Abgelehnt wird er, ohne etwas zu ändern,
- solange die Gruppe offene Konflikte hat (eine Schlüsselzahl ist doppelt vergeben, oder eine Mannschaft mit Spielwoche hat eine Schlüsselzahl, die weder gewünscht noch ähnlich ist): „Lösen Sie zuerst alle Konflikte, bevor Sie Heim- und Auswärtsspiele ausgleichen." Eine Mannschaft, die nach einem unvermeidbaren Konflikt eine ähnliche Schlüsselzahl behalten hat, gilt dabei als gelöst;
- solange eine Mannschaft mit Spielwoche noch keine Schlüsselzahl hat: „Vergeben Sie zuerst allen Teams mit Woche eine Schlüsselzahl, bevor Sie Heim- und Auswärtsspiele ausgleichen."

Der Hinweis nach dem Ausgleich lautet „Heim-/Auswärtsspiele ausgeglichen: Summe der Abweichungen x → y.", wenn Schlüsselzahlen geändert wurden, sonst „Die Heim-/Auswärtsspiele sind bereits bestmöglich ausgeglichen (Summe der Abweichungen: x)." Lässt sich die Gruppe nicht ausgleichen, nennt der Hinweis die Gruppe und dass ihre Schlüsselzahlen unverändert bleiben.

## 6.4 Kontrolle und Übergabe

Nach der Generierung empfiehlt es sich, die Ergebnisse in der **Gruppenansicht** (siehe [5.2 Gruppenansicht](05_startbildschirm.md#52-gruppenansicht)) zu kontrollieren.
Da nun alle Teams eine Schlüsselzahl haben sollten, sind alle Zeilen grün, orange (im Konfliktfall oder wenn eine Mannschaft ohne Spielwoche ihre Heim-/Auswärtsvorgaben nicht erfüllt bekommt; nicht erfüllte Spielfreiwünsche färben nicht orange) oder weiß (bei Mannschaften ohne Spielwoche und ohne Vorgaben) eingefärbt.
Mithilfe dieser Übersicht können Sie die Schlüsselzahlen in Click-TT oder in ein sonstiges Verwaltungssystem übertragen.

> **Beispiel: Gruppenansicht – Erwachsene Bezirksoberliga nach der Generierung**
>
> Nach der Generierung hat jedes Team eine Schlüsselzahl erhalten.
> Alle Zeilen sind nun **grün** (oder **orange**, falls Konflikte auftreten, bzw. **weiß** bei Mannschaften ohne Spielwoche und ohne Vorgaben):
>
> ![Gruppenansicht nach der Generierung](../png/063-gruppensicht-nach-generierung.png)
>
> Alle 12 Schlüsselzahlen (1–12) sind genau einmal vergeben – es gibt keine Konflikte.
> Die Spalte "Wunsch" zeigt die aus der Vereins-Schlüsselzahl abgeleiteten Wunschzahlen.
> Beim 1. FC Saarbrücken-TT I ist kein Wunsch eingetragen, da der Verein keine vorgegebene Schlüsselzahl und auch keine Spielwoche hatte – die Zeile ist daher weiß, und die Zahl 4 wurde frei zugewiesen.

> **Beispiel: Gruppenansicht 1. Bezirksliga 3 Erwachsene nach der Generierung**
>
> Die 1. Bezirksliga 3 enthält nach der Generierung einen aufgelösten Konflikt: Die orange markierte Zeile kennzeichnet ein Team, bei dem die zugewiesene Schlüsselzahl von der Wunsch-Schlüsselzahl abweicht. Im Vorfeld wurde ein Konflikt zwischen SV Werder Bremen IV und TTS Borsum II dahingehend aufgelöst, dass Bremen die Schlüsselzahl 4, und Borsum die ähnliche Schlüsselzahl 5 zugewiesen wurde (Abschnitt [6.1 Konflikte beheben](#61-konflikte-beheben)).
>
> ![Gruppenansicht mit Konflikt (orange markierte Zeilen)](../png/063-gruppensicht-mit-konflikt.png)

> **Beispiel: Vereinsansicht – Vergabe von parallelen und gegenläufigen Schlüsselzahlen**
>
> Der folgende Screenshot zeigt die ermittelten Schlüsselzahlen für die Mannschaften von Borussia Duesseldorf.
> Durch die Generierung wurden die Vereins-Schlüsselzahlen **A=7, B=1, X=1, Y=6** ermittelt:
>
> ![Vereinsansicht nach der Generierung](../png/063-vereinssicht-nach-generierung.png)
>
> An diesem Beispiel lassen sich mehrere Aspekte ablesen:
> - Alle Erwachsenen-Teams in Woche A erhalten Schlüsselzahl **7** (die Vereins-Schlüsselzahl für Spielwoche A). Die Damen-Mannschaft spielt ebenfalls in Woche A, aber in einer Gruppe mit Rastergröße 10, und erhält daher die *parallele* Schlüsselzahl **6**.
> - Alle Teams in Woche B erhalten Schlüsselzahl **1** – die gegenläufige Zahl zu 7 im 12er-Raster.
> - Alle Teams in Woche X erhalten Schlüsselzahl **1** (Vereins-Schlüsselzahl für Spielwoche X im 10er-Raster).
> - Alle Teams in Woche Y erhalten Schlüsselzahl **6** – die gegenläufige Zahl zu 1 im 10er-Raster.
> - **Ausnahme**: Borussia Duesseldorf II in der Jugend 13 hat Schlüsselzahl **10** statt 1, obwohl es in Woche X spielt. Das liegt daran, dass zwei Teams desselben Vereins in derselben Gruppe spielen und daher nicht dieselbe Schlüsselzahl erhalten können. Die Zahl 10 ist im 10er-Raster eine *ähnliche* Schlüsselzahl zu 1.

Zusätzlich können Sie die Ergebnisse über den Link **Ergebnisse exportieren** in der Seitenleiste als CSV-Datei herunterladen (siehe [7.2 Ergebnisse exportieren](07_sonstige_funktionen.md#72-ergebnisse-exportieren)).

---

[← 5. Übersicht](05_startbildschirm.md) | [Inhaltsverzeichnis](README.md) | [7. Sonstige Funktionen →](07_sonstige_funktionen.md)
