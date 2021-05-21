Das Admin-Interface erlaubt es dir, administrative Funktionen auszuführen, wie z. B. das Erstellen neuer Art-Net-Knoten, das Trennen und Verbannen von Benutzern oder das Lesen des Logs der Anwendung.

***

# Login
Wenn du das Admin-Interface öffnest, musst du dich einmalig mit dem Admin-Passwort anmelden. Danach ist deine IP-Adresse autorisiert und du wirst nicht mehr nach dem Passwort gefragt, bis entweder der Server neu startet oder das Admin-Passwort geändert wird.
Das Admin-Passwort wird immer in der Konsole beim Start und nach einer Änderung protokolliert.
![Admin-Passwort](https://github.com/gelaechter/ArtNetDirector/blob/master/.github/wiki/admin/password.png)

***

# Benutzer
![Admin Benutzer Seite](https://github.com/gelaechter/ArtNetDirector/blob/master/.github/wiki/admin/users.png)
1. Die Navigationsleiste lässt dich zwischen verschiedenen Dingen wählen, die du verwalten möchtest. Benutzer, Knoten, das Log, oder die Einstellungen.
2. Die Benutzernamen-Spalte zeigt die Benutzernamen der Benutzer an. Sie können mit einem Klick auf den Bleistift bearbeitet werden.
3. Die Spalte IP-Adresse zeigt die IP-Adressen der Benutzer an.
4. Die Spalte "Übertragen an Knoten" zeigt, für welche Knoten ein Nutzer die Übertragung umgeschaltet hat.
5. In der Spalte "Disconnect" kannst du die Verbindung zu den Nutzern trennen. Sie werden dann auf die [disconnected page] (https://github.com/gelaechter/ArtNetDirector/wiki/Other-pages#disconnected-page) umgeleitet.
6. In der Spalte "Ban" kannst du Benutzer sperren. Sie können sich erst wieder verbinden, wenn sie in den [Einstellungen](https://github.com/gelaechter/ArtNetDirector/wiki/De:Admin-interface#Einstellungen) wieder zugelassen werden.

***

# Knoten
![Admin Benutzer Seite](https://github.com/gelaechter/ArtNetDirector/blob/master/.github/wiki/admin/nodes.png)
1. Die Namensspalte zeigt den Namen des Knotens an. Das ist das, was die Benutzer auf der [Benutzerseite](https://github.com/gelaechter/ArtNetDirector/wiki/De:User-interface) sehen
2. Die Spalte IP-Adresse zeigt die konfigurierte IP-Adresse des Knotens an. An diese Adresse werden die Art-Net Pakete von den Benutzern gesendet.
3. Die Spalte Universe zeigt das konfigurierte Art-Net Universe des Knotens an. Bevor ein Art-Net-Paket an diesen Knoten gesendet wird, wird sein Universum auf den konfigurierten Wert geändert.
4. Die Spalte "Knoten bearbeiten" ermöglicht es dir, die Eigenschaften eines Knotens zu bearbeiten, indem du auf den Bleistift klickst.
5. Die Spalte "Entfernen" erlaubt es dir, einen Knoten zu entfernen, indem du auf die Schaltfläche "Knoten entfernen" klickst.
6. Die Eigenschaften dieses Knotens sind derzeit editierbar, was durch die graue Farbe angezeigt wird. Die Änderungen werden übernommen, wenn du auf das Häkchen klickst.

***

**Knotenerstellung**
7. In das Namensfeld trägst du den gewünschten Namen des Knotens ein.
8. In das Feld IP-Adresse trägst du die gewünschte IP-Adresse des Knotens ein.
9. In das Feld Universe kannst du das gewünschte Universum des Knotens eintragen.
10. Du drückst dann auf den Create Button, um den Knoten zu erstellen.

***

# Log
Der Log Reiter spiegelt die Logging Ausgabe des Server-seitigen Codes wider. Dies kann nützlich sein, um serverseitige Probleme vom Client aus zu diagnostizieren.
Wenn es ungelesene Teile des Logs gibt, wird ein kleiner roter Punkt daneben erscheinen.

![log indicator](https://github.com/gelaechter/ArtNetDirector/blob/master/.github/wiki/admin/log_indicator.png)

***

# Einstellungen
![Einstellungs Reiter](https://github.com/gelaechter/ArtNetDirector/blob/master/.github/wiki/admin/settings.png)
1. Die Karte "Gebannte Benutzer" gibt dir einen Überblick über die gebannten Benutzer und ermöglicht es dir, Benutzer zu entsperren, indem du den Button "Benutzer entsperren" drückst.
2. Die Karte "Admin-Passwort ändern" ermöglicht es dir, das Admin-Passwort zu ändern, wobei die beiden Passwortfelder übereinstimmen müssen.
3. Die Karte "Port Settings" ermöglicht es dir, den Port des Webservers zu ändern. Dieser ist standardmäßig auf 7000 eingestellt. Nach der Änderung wird der Server neu gestartet und versucht, den neuen Port zu übernehmen. Wenn das nicht funktioniert, wird er zum alten Port zurückkehren. Ports unter 1024 sind unter Linux nur erlaubt, wenn du den Server mit Admin-Rechten betreibst.

***

# Datei
![Einstellungsseite](https://github.com/gelaechter/ArtNetDirector/blob/master/.github/wiki/admin/file.png)
1. Mit dem "Öffnen" Button kannst du eine Datei in die Anwendung laden. Dies öffnet einen Dateidialog, um eine Datei von deinem Computer zu öffnen. Es lädt dann Benutzer und Knoten aus einer .atd Datei.
2. Mit der Schaltfläche "Datei" kannst du eine Datei auf der Festplatte speichern. Die Benutzer und Knoten mit all ihren Eigenschaften werden in dieser Datei gespeichert.