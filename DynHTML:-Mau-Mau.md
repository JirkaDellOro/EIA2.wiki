### Korrektur AD von letzter Woche

Überarbeiten Sie ihr AD der Boxes Aufgabe aus der letzten Woche mit Hilfe der Rückmeldung die Sie durch die Tutoren erhalten haben sowie dem heute in der Vorlesung Gelernten.

## Mau Mau

Bereiten Sie ein Browserbasiertes Mau Mau Spiel vor. In dieser ersten Aufgabe sollen die Spielfläche mit Ablage- und Nachziehstapel, sowie die Handkarten eines Spielers dynamisch generiert und dargestellt werden.

Nach Aufruf der Webseite gibt der Spieler die Anzahl der Handkarten ein, die ein Spieler zu Spielbeginn erhalten soll. Nach Bestätigung wird das Bild aufgebaut und der Nachziehstapel so wie die Handkarten dargestellt. Die Handkarten werden dabei zufällig aus der Gesamtmenge der MauMau Karten (Skatdeck) ausgewählt. Die visuelle Gestaltung der Karten kann äußerst schlicht gehalten werden und muss nur aus der Kartenfarbe im Hintergrund und einem Text, im einfachsten Fall der Kartenwert mit dem Symbol (♥♦♣♠) bestehen. Andere Gestaltungen (weißer Hintergrund, dafür farbiger Text) sind auch denkbar.

*Anwendungsfalldiagramm*  
![](https://i.imgur.com/MeCQcAJ.png)

Bezüglich der Umsetzung ist zu beachten, dass der HTML-Code im Wesentlichen nur einen Aufruf eines Scripts enthalten soll, welches dann die Seite aufbaut. Auch eine grundsätzliche Aufteilung von Spielbereichen für Handkarten, Ablage- und Nachziehstapel können in der HTML-Datei definiert sein.

### Vorgehensweise

1. Skizzieren Sie zunächst das fertig aufgebaute Spielfenster. Notieren sie daran sogleich die Typen der erforderlichen HTML-Elemente und deren Attribute. Notieren Sie ebenfalls bereits Formateigenschaften, die später in zugehörigen Stylesheets definiert sein können.
1. Konzipieren Sie das Programm mit Hilfe vollständiger und aussagekräftiger Aktivitätsdiagramme.
    - Überlegen Sie dabei, in welcher Form Sie die Information zu den existierenden Karten bereit stellen können, wie daraus zufällig Karten gezogen werden können und dabei keine Karte mehrfach gezogen wird. Notieren Sie diese Form außerhalb des Aktivitätsdiagrammes.
    - Beginnen Sie zunächst mit einem groben Ablauf der wenige, übergeordnete Aktivitäten enthält. Schlüsseln Sie dann die Aktivitäten in eigenen Diagrammen auf. (Divide and Conquer Methode)  
    - Beachten Sie, dass ein Konzept sicher nicht im ersten Wurf gelingt, sondern es einige Iterationen brauchen wird, um zu einem tragfähigen Plan zu kommen. Jede Version kann dabei die Grundlage für die nächste, verbesserte Version darstellen.
    - Konzept inklusive Skizze müssen zum Praktikum vorliegen. Lassen Sie ihr Konzept von den Betreuern prüfen und stellen Sie qualifizierte Fragen dazu.
1. Beginnen Sie dann mit der Implementation. Halten Sie HTML, JS und CSS weitestgehend getrennt in eigenen Dateien. Beachten Sie den Ast "Coding Style" der EIA2-Mindmap. Eine strikte Einhaltung der dort angeführten Regeln ist erforderlich.

*Achten Sie darauf, dass Sie nur die vorliegende Aufgabe bearbeiten und nicht schon weiter denken.*

Verlinken Sie das aktualisierte Diagramm aus der letzten Aufgabe, das aktuelle Konzept sowie Ihre (ausführbare) html Datei im Steckbrief. Beim Klick auf den Link sollten die Betreuer direkt auf die oben genannten Dateien weitergeleitet werden, und nicht erst in Ihrem Repository nach der richtigen Datei suchen müssen.

### Recherchehinweise
Die folgenden TS/JS-Anweisungen könnten sich je nach Ihrer Vorgehensweise als nützlich erweisen.

- Math.random
- Math.floor
- Array.splice
- String.substr