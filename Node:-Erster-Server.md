Der Code aus der Vorlesung wurde wie angekündigt zu einem kleinen Serverprogramm erweitert, die Datei wurde zudem umbenannt in `Server.ts`. Studieren Sie ihn sorgfältig und ziehen sie die in der Mindmap referenzierten Dokumentationen hinzu. Bringen Sie dann diesen Server zunächst bei Ihnen lokal zum Laufen, dann auf Heroku. Leistungsnachweis ist der kommentierte Code zum Praktikumtermin und ein Protokoll zu den Experimenten mit entsprechenden Erklärungen bis zur Abgabe am Sonntag. Gehen Sie also folgendermaßen vor:   

## 1. Vorbereitung/Recherche
1. Übernehmen Sie Server.ts in Ihr Repository 
2. Kommentieren Sie jede Zeile des Codes und erklären Sie, was passiert und wozu. Dieser Aufgabenteil ersetzt die Konzeption und muss bis Donnerstagmorgen zum Praktikum erledigt und über einen Steckbrieflink verfügbar sein.
## 2. Lokale Implementation
1. Übernehmen Sie die Datei node.d.ts in Ihr Repository auf der obersten Ebene. 
1. Starten Sie nun den Server lokal auf Ihrem Entwicklungsrechner mit node ....
1. Rufen sie die im Browser den URL "http://localhost:8100/" auf. Beobachten Sie die Serverausgaben in der Systemkonsole.
1. Schreiben Sie ein wenig Text hinter den letzten Schrägstrich des URL und schicken Sie den Aufruf erneut ab. Erklären Sie, was passiert.
1. Passen Sie den Request-Handler so an, dass der eingegebene Text nicht nur auf der Website, sondern auch im Terminal erscheint. Prüfen Sie das Ergebnis.  
1. Finden Sie heraus, wie Sie den lokalen Server beenden können.
## 3. Externe Implementation
1. Übernehmen Sie die Datei package.json in Ihr Repository auf der obersten Ebene und passen Sie diese an.
1. Implementieren Sie den Code auf Heroku. Prüfen Sie die Lauffähigkeit auf diesem Remotesystem.
1. Erstellen Sie in Ihrem Steckbrief einen Link zu Ihrer Heroku-App samt beispielhafter Query-Daten in der URL. Durch einen Klick darauf soll in einem neuen Browsertab die App gestartet, die mitgegebenen Daten verarbeitet und die Response dargestellt werden.
## 4. Anbindung des Weihnachtsbaumkonfigurators
1. Bringen Sie ihrem Weihnachtsbaumkonfigurator bei, zunächst seine Daten bei Klick des Users auf einen Submit-Button an Ihren lokalen Server zu schicken. Überprüfen Sie die Daten in der URL und der Ausgabe des Servers. Sind diese sinnvoll strukturiert, so dass eine Bestellung daraus abgeleitet werden kann?
1. Schließlich soll der Konfigurator Ihre Heroku-App aufrufen und die Daten dorthin übergeben.
## 5. Abgabe
Machen Sie den Konfigurator und die Dokumentation ihrer Erfahrungen über den Steckbrief verfügbar.