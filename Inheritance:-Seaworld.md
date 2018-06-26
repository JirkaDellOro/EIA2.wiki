### Vorbereitung
- Erweitern Sie den Code aus der Vorlesung. Implementieren Sie eine weitere Subklasse von DavidStar, welche zur Darstellung auf die Methode der Superklasse zurückgreift, jedoch ein anderes Bewegungsmuster implementiert. Lassen Sie im Hauptprogramm zusätzlich Objekte dieser Superklasse erzeugen, die mit den anderen erscheinen. Nutzen Sie hierzu die Polymorphie (Vielgestaltigkeit) des Davidsterns, so wie wir das bereits beim Rechteck getan haben. Objekte ihrer Subklasse sind schließlich auch "nur" Davidsterne.
- Bei Mausklick auf den Canvas soll an der Stelle des Clicks ein neues Objekt einer der drei Klassen erscheinen und in der Folge mit animiert werden. Welche Klasse dabei Verwendung findet, soll zufällig entschieden werden.  

### Aufgabe
Entwerfen Sie eine Superklasse, von der alle bewegten Objekte ihrer Unterwasserwelt abgeleitet werden können. Refaktorieren Sie die Klassen dieser Objekte derart, dass sie nun sinnvoll Subklassen dieser Superklasse darstellen. Refaktorieren Sie schließlich das Hauptprogramm entsprechend und nutzen Sie dabei die Polymorphie. Alle Objekte sollten nun nur noch in einem Array vom Typ der Superklasse verwaltet werden.  


**Konzeption**
Zeichnen Sie ein vollständiges Klassendiagramm aller ihrer Klassen inklusive Vererbungsrelationen. Erstellen Sie zudem ein Aktivitätsdiagramm für die Bewegungsmethode der Honigbienen. Studieren Sie zunächst den Code aus der Vorlesung, der nachträglich erweitert wurde.

**Bonusaufgabe**
Erweitern Sie die Honigbienenklasse um eine Information zu ihrem Nektarfüllstand und um eine Job-Information, die angibt, was die Biene gerade tut. Sie soll zu einer zufällig gewählten Blume fliegen, dort Nektar tanken, zum Bienenkorb zurückfliegen und sich dort übergeben. Implementieren Sie ein entsprechend komplexes Verhalten, so dass die Instanzen der Klasse dieses Honigsammeln darstellen und an den Blüten sowie am Bienenkorb verharren um den Füllstand langsam zu ändern.

