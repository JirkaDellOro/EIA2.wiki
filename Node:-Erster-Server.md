Der Code aus der Vorlesung wurde wie angekündigt vervollständigt und noch etwas erweitert, die Datei wurde zudem umbenannt in `Server.ts`. Studieren Sie ihn sorgfältig. Clonen Sie hierzu das Github-Repository EIA2-S18_Node und beantworten sie dabei die unten gestellten Fragen. Nutzen Sie hierzu ausgiebig die in der Mindmap referenzierten Dokumentationen. Kern dieser Aufgabe ist die eigene Recherche mit Hilfe der Quellen, der Nachweis ist ein Dokument mit den Antworten und Beschreibungen, welches statt des Konzeptes bis Sonntag zu erstellen und über den Steckbrief zu verlinken ist.  

## 1. Vorbereitung
1. Was beschreibt das Interface AssocStringString und wozu kann es verwendet werden?
1. Was geschieht in Zeile 9 und was ist das Ergebnis?
1. Was geschieht in Zeile 25von ServerTest.ts?  
`let query: AssocStringString = Url.parse(_request.url, true).query;`
1. Wie arbeitet die `for-in`-Schleife in Zeile 29?
1. Was bewirkt die Header-Information "Access-Control-Allow-Origin"?  
## 2. Lokale Implementation
1. Erstellen Sie ein eigenes Projekt mit zugehörigem Github-Repository und kopieren Sie den Code dort hinein. Bringen Sie ihn lokal auf Ihrem Rechner zum Laufen. Experimentieren Sie mit der Datenübertragung zum `localhost` und beobachten Sie die Terminalausgaben.
1. Passen Sie den Request-Handler so an, dass alle Query-Daten nicht nur im Terminal, sondern auch in der Response erscheinen. Prüfen Sie das Ergebnis.  
## 3. Externe Implementation
1. Implementieren Sie den Code auf Heroku. Prüfen Sie die Lauffähigkeit auf diesem Remotesystem.
1. Erstellen Sie in Ihrem Steckbrief einen Link zu Ihrer Heroku-App samt beispielhafter Query-Daten in der URL. Durch einen Klick darauf soll in einem neuen Browsertab die App gestartet, die mitgegebenen Daten verarbeitet und die Response dargestellt werden.




