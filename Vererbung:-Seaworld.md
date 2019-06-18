## Vorbereitung
_(freiwillig, empfohlen)_

- Nehmen Sie den Code aus der Vorlesung und implementieren Sie eine weitere Subklasse von IceCone, welche zwar gleich gezeichnet wird, aber ein anderes Bewebungsmuster beinhaltet. Erzeugen Sie einige Instanzen dieser Klasse zusätzlich im Hauptprogramm und nutzen Sie die Polymorphie zur Verwaltung.

- Fügen Sie beim Klick auf den Canvas an der Stelle, auf die geklickt wurde, eine neue Instanz einer der drei Klassen hinzu. Die Auswahl der Klasse soll zufällig sein.

## Aufgabe
Entwerfen Sie eine Superklasse, von der alle bewegten Objekte ihrer Unterwasserwelt abgeleitet werden können. Refaktorieren Sie die Klassen dieser Objekte derart, dass sie nun sinnvoll Subklassen dieser Superklasse darstellen. Refaktorieren Sie schließlich das Hauptprogramm entsprechend und nutzen Sie dabei die Polymorphie. Alle Objekte sollten nun nur noch in einem Array vom Typ der Superklasse verwaltet werden.

Bei Klick oder Touch in die Unterwasserwelt sollen an der betreffenden Stelle einige Futterflocken entstehen, die langsam zu Boden sinken und dort liegen bleiben.

## Konzeption
Zeichnen Sie ein vollständiges Klassendiagramm aller ihrer Klassen inklusive Vererbungsrelationen. Erstellen Sie zudem ein Aktivitätsdiagramm für den Klick/Touch und die Bewegungslogik der Futterflocken.

## Implementation

Refaktorieren und erweitern Sie Ihren Code syntaktisch korrekt und unter strenger Berücksichtigung der Stilregeln. Implementieren Sie zudem sinnvolle Konstruktoren.