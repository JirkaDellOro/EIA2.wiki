- DOM-Hierarchy
- setTimeout
- Code-Aufbau, Listenerinstallation und Main an den Anfang, Funktionen weiter unten.
- target
- Hand sortieren

Uno wird interaktiv. Die Spielerin kann durch Klick oder Touch auf eine Handkarte diese ausspielen. Die Karte verschwindet dadurch von seiner Hand, die gleiche Karte erscheint auf dem Ablagestapel. Durch Klick oder Touch auf den Nachziehstapel nimmt sie eine zufällige Karte vom Deck auf die Hand. Letzteres geschieht auch, wenn sie auf der Tastatur die Leerzeichentaste drückt.

Wir spielen Uno!

Gegeben sei ein Array, welches die 32 Spielkarten eines Skatblattes als Zeichenketten darstellt in der Form
```
["Karo 7", "Karo 8", "Karo 9", .... , "Kreuz Dame", "Kreuz König", "Kreuz As"]
```
Stellen Sie auf einer Webseite einen Nachziehstapel von Spielkarten dar. Klickt der Spieler (Nutzer) auf den Nachziehstapel, wird zufällig eine Karte aus dem Array ausgewählt und die entsprechende Karte an einer anderen Stelle des Bildschirms als Handkarte des Spielers dargestellt. So kann er bis zu fünf Karten auf die Hand ziehen. Klickt er auf eine seiner Handkarten, wird diese von der Hand entfernt und es erscheint die gleiche Karte auf einem Ablagestapel neben dem Nachziehstapel. Der Spieler kann immer wieder Karten nachziehen, bis zu einem Maximum von 5, und ablegen, bis der Nachziehstapel leer ist, also alle Karten aus dem Array gezogen wurden.
