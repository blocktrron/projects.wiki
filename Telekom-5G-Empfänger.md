Umkonfiguration des 5G Empfängers der Telekom.

### Motivation:
Ziel ist es das Hybrid 5G Modem, welches für den Einsatz mit dem Smart4 vorgesehen ist umzukonfigurieren, so dass auch andere Simkarten akzeptiert werden.
Es wird am Beispiel der Telekom Simkarte vorgenommen. Für andere Provider müssen auch andere APNs gesetzt werden.


### Allgemeine Informationen:
192.168.225.1/24 (DHCP Server Aktiv)

Es gibt 2 Webinterfaces welche über folgende Adressen erreichbar sind:
http://192.168.225.1/  Webinterface der Telekom
http://192.168.225.1/html/login/index.htm# Arcadyan Webinterface

Gerät nicht mit einer Hybridsimkarte starten, da danach die Firmware geupdatet wurde.


### Kurzfassung der Todos:
Autoupdate deaktivieren
SIM Pin einspeichern
APN einstellen
APN Typ muss auf IPv6 gesetzt sein. Das Gerät unterstützt nur IPv6 only!
APN: internet.v6.telekom
Herausforderung: die Einstellungen werden ggf. wieder vergessen!
 -> ADB Shell für persistente Änderung genutzt

### Getestet mit:
Ihr Geräte-Modell: 5G-Empfänger SE
Firmware-Version: 010149.1.0.005.3
Datum der Firmware: 03.09.2022


### Schritt für Schritt
 - 5G Empfänger aufschrauben, um an den USB Port zu kommen.

 - Mitgelieferten POE anschließen,
     - Link Port an den Laptop
     - Power Port an den 5G Empfänger
     - Strom an POE Adapter anschließen
     - Standard USB Kabel (USB entsprechend eigenem Laptop zu Micro USB am 5G Empfänger) verbinden

 - Autoupdate deaktivieren.
     - Weboberfläche der Telekom (http://192.168.225.1/) aufrufen
     - System auswählen
     - autoupdate deaktivieren

 - Aufbauen einer Seriellen Verbindung
     - Cutecom hilft schnell über die grafische Benutzeroberfläche den richtigen USB Port zu finden.
     - Nach dem Verbinden steht in der untersten Zeile: Device Quectel RG520N-EU
     - Damit lässt sich identifizieren, ob man mit dem richtigen Gerät verbunden ist.

     - Mit picocom lässt sich gut eine Verbindung von der Console aus realisieren.
            - z.B. `sudo picocom /dev/ttyUSB3 -b 19200`

 - Befehle über die Serielle absetzen
     - mit at <ENTER> lässt sich prüfen, ob die Verbindung funktioniert (OK muss zurück kommen)

     - Aktivieren der ADB Shell: `at+qcfg="usbcfg",0x2C7C,0x0801,1,1,1,1,1,1,0`
     - Neustart des Modems mit `at+cfun=1,1`

     - `AT+CGDCONT?`   Dient der Abfrage der aktuellen APN Konfiguration, welche je nach zu nutzendem Provider abgefragt werden muss.

     - Status Internetverbindung: `at+cereg?`
          - `+CEREG: 0,0` - nicht registriert nicht versucht zu verbinden

     - mit der Simkarte interagieren:
          - `at+cimi` - Imsi kommt zurück

     - PIN auf für die Simkarte eingeben:
          - `at+CPIN="1234"`

 - ADB shell starten (`sudo apt install adb` falls die adb shell noch nicht installiert ist
      - `sudo adb shell`
      - `vi /etc/config/.glbcfg` editieren Hybrid apn ändern
             - Neu: `ARC_USB_DONGLE_Apn=internet.telekom`
             - Neu: `ARC_USB_DONGLE_PinCode=1234`
               - Nur wenn SIM Karte über eine PIN verfügt.
             - Neu: `ARC_USB_DONGLE_IpType=3`
               - Ändert APN Typ auf IPv4v6 (1: IPv4 only 2: IPv6 only)
 - Nach einem Neustart sollte alles gehen
   - WICHTIG: Neustart muss durch Powercycle gemacht werden (Nicht über WebUI / ADB)


### Factory Reset

Nach einem Factory Reset in der Telekom Firmware muss das Gerät einmalig über die Web-UI beu gestartet werden. Ansonsten sind in der `.glbcfg` Datei nicht die Gerätespezifischen einstellungen für den 5G Betrieb.
