Studieren Sie den Code aus der Vorlesung sorgfältig und ziehen sie die in der Mindmap referenzierten Dokumentationen hinzu. 

# http://bit.ly/2GIi90H

## 1. Vorbereitung/Recherche
1. Übernehmen Sie die Server.ts in Ihr Repository 
2. Kommentieren Sie jede Zeile des Codes und erklären Sie, was passiert und wozu. Dieser Aufgabenteil ersetzt die Konzeption und muss bis Donnerstagmorgen zum Praktikum erledigt und über einen Steckbrieflink verfügbar sein.

## 2. Lokale Implementation
1. Installieren Sie über npm `@types/node` in Ihrem Repository Ordner. 
1. Starten Sie nun den Server lokal auf Ihrem Entwicklungsrechner mit node ....
1. Rufen sie im Browser den URL "http://localhost:8100/" auf. Beobachten Sie die Serverausgaben in der Systemkonsole.
1. Schreiben Sie ein wenig Text hinter den letzten Schrägstrich des URL und schicken Sie den Aufruf erneut ab. Erklären Sie, was passiert.
1. Passen Sie den Request-Handler so an, dass der eingegebene Text nicht nur auf der Website, sondern auch im Terminal erscheint. Prüfen Sie das Ergebnis.  
1. Finden Sie heraus, wie Sie den lokalen Server beenden können.

## 3. Externe Implementation
1. Übernehmen Sie die Datei package.json in Ihr Repository auf der obersten Ebene und passen Sie diese an.
1. Implementieren Sie den Code auf Heroku. Prüfen Sie die Lauffähigkeit auf diesem Remotesystem.
1. Erstellen Sie in Ihrem Steckbrief einen Link zu Ihrer Heroku-App samt beispielhafter Query-Daten in der URL. Durch einen Klick darauf soll in einem neuen Browsertab die App gestartet, die mitgegebenen Daten verarbeitet und die Response dargestellt werden.

_Die Hochschule bietet zusammen mit dem Land eine Studierendencloud an, über die man seine eigenen Server starten und verwalten kann (https://studicloud.hs-furtwangen.de/). Wer sich etwas tiefergehend mit der Thematik Server beschäftigen möchte, kann ja versuchen, seinen eigenen Server auf der Studi-Cloud statt auf Heroku aufzusetzen._

## 4. Anbindung des Eisdealers
1. Bringen Sie Ihrer Eisdealerseite bei, zunächst ihre Daten bei Klick des Users auf einen Submit-Button an Ihren lokalen Server zu schicken. Überprüfen Sie die Daten in der URL und der Ausgabe des Servers. Sind diese sinnvoll strukturiert, so dass eine Bestellung daraus abgeleitet werden kann? Wenn nicht, passen Sie ihre Seite so an, dass die Daten sinnvoll strukturiert sind.
1. Schließlich soll die Eisdealer Seite Ihre Heroku-App aufrufen und die Daten dorthin übergeben.

## 5. Abgabe
Machen Sie die Eisdealerseite und die Dokumentation ihrer Erfahrungen sowie den in Teil 3 genannten Direktlink über den Steckbrief verfügbar.