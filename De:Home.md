<!-- PROJEKTLOGO -->
<p align="center">
  <a href="https://github.com/gelaechter/ArtNetDirector/wiki">🇬🇧 English</a>
  &nbsp;
  <a href="https://github.com/gelaechter/ArtNetDirector/wiki/De:Home">🇩🇪 Deutsch</a>
</p>
<p align="center">


</br>

  <a href="https://github.com/gelaechter/ArtNetDirector">
    <img src="https://github.com/gelaechter/ArtNetDirector/blob/master/src/main/resources/banner.png" alt="Logo" width="400">
      </a>

<h1 align="center">ArtNet Director</h1>

  <p align="center">
    Eine Client-Server basierte Anwendung zur selektiven Verteilung von Art-Net Paketen.
    <br />
    <a href="https://github.com/gelaechter/ArtNetDirector/wiki"><strong>Lies die Dokumentation »</strong></a>
    <br />
    <br />
    <a href="https://github.com/gelaechter/ArtNetDirector/issues">Bug melden</a>
    ·
    <a href="https://github.com/gelaechter/ArtNetDirector/issues">Feature anfordern</a>
    ·
    <a href="https://github.com/gelaechter/ArtNetDirector/issues">Frage stellen</a>

  </p>
</p>

# Über
ArtNet Director ist eine Client-Server basierte Anwendung, für die selektive Umleitung von Art-Net Paketen. Sein ursprünglicher Zweck ist es, das Umschalten zwischen mehreren Benutzern zu erleichtern, wenn diese auf eine begrenzte Anzahl von Art-Net-Knoten beschränkt sind. Ein Beispiel hierfür ist ein Klassenzimmer mit mehreren Personen, die sich ein einziges Lampengestell teilen, das mit einem einzigen Art-Net-Knoten verbunden ist. Die Schüler können dann schnell zwischen den Nutzern dieses Knotens wechseln.

Die Bedienung erfolgt über ein Webinterface, d.h. die Anwendung läuft als Server auf einem anderen Computer, auf den dann andere Computer in einem lokalen Netzwerk über einen Webbrowser zugreifen können. Das Webinterface ist dann in zwei Teile aufgeteilt: Das [Benutzerinterface](https://github.com/gelaechter/ArtNetDirector/wiki/User-interface) und das [Admininterface](https://github.com/gelaechter/ArtNetDirector/wiki/Admin-interface).

Das Benutzerinterface ist der Ort, an dem ein Benutzer die Übertragung von Art-Net Paketen für jeden konfigurierten Knoten umschalten kann. Gleichzeitig zeigt es den Sende-Toggle-Status der anderen verbundenen Benutzer an und ob ein Benutzer gerade Pakete sendet.

Das Admin-Interface erlaubt es Administratoren, administrative Funktionen auszuführen, wie z.B. neue Art-Net-Knoten zu erstellen, Benutzer zu trennen und zu bannen oder das Log der Anwendung zu lesen.

# Verwendung
Um das Programm zu benutzen, wird zuerst die Anwendung auf einem Computer gestartet. Ein Administrator erstellt dann im Admin-Interface Knoten, an die die Benutzer später ihre Art-Net Pakete senden werden. Alle Benutzer öffnen dann die Adresse dieses Computers in einem Webbrowser, du kannst die Adresse im Log der Anwendung finden. In ihrer DMX-Software setzen sie den Zielknoten auf die IP-Adresse des Rechners, auf dem die Anwendung läuft. Die Benutzer können dann auf der Benutzeroberfläche im Web umschalten, zu welchen Knoten sie ihre Art-Net Pakete senden wollen. 