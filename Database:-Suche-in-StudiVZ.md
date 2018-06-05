Entnehmen Sie dem Code aus der Vorlesung die Bestandteile, die Sie für die Erweiterung Ihres StudiVZ-Codes brauchen, so dass die Daten nicht mehr im Arbeitsspeicher des Servers gehalten werden, sondern in einer Mongo-Datenbank.

Konzipieren Sie die Erweiterung dieser Client-Server-Anwendung um die Möglichkeit, den Datenbankserver nach Datensätzen mit bestimmten Matrikelnummern suchen zu lassen. Erstellen Sie Aktivitätsdiagramme für die erforderlichen Erweiterungen in den Programmteilen Server und Database.

Implementieren Sie schließlich die Erweiterungen und stellen Sie die Lauffähigkeit im Netz mit Heroku und mLabs her. Damit Heroku weiß, dass die Node-API für MongoDB eingebunden werden muss, muss in der Datei package.json unter dependencies "mongodb" eingetragen.