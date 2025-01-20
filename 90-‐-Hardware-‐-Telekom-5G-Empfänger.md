Umkonfiguration des 5G Empfängers der Telekom.

### Motivation:
Ziel ist es das Hybrid 5G Modem, welches für den Einsatz mit dem Smart4 vorgesehen ist umzukonfigurieren, so dass auch andere Simkarten akzeptiert werden.
Es wird am Beispiel der Telekom Simkarte vorgenommen. Für andere Provider müssen auch andere APNs gesetzt werden.

### wichtiger Hinweis:
Neue Versionen der Firmware unterbinden den Zugriff entsprechend dieser Anleitung. 
Die Firmwareversion 010149.1.0.008.0 ist nicht mit dieser Anleitung kompatibel. Ab welcher Version konkret die Funktion weggefallen ist, kann nur getestet werden.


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

### Getestet mit:
Ihr Geräte-Modell: 5G-Empfänger SE
Firmware-Version: 010149.1.0.005.3
Datum der Firmware: 03.09.2022


### Schritt für Schritt
#### Präambel
 - 5G Empfänger aufschrauben, um an den USB Port zu kommen.

 - Mitgelieferten PoE Adapter anschließen,
     - Link Port an den Laptop
     - Power Port an den 5G Empfänger
     - Strom an POE Adapter anschließen
     - Standard USB Kabel (USB entsprechend eigenem Laptop zu Micro USB am 5G Empfänger) verbinden

#### Autoupdate Deaktivieren
 - Weboberfläche der Telekom (http://192.168.225.1/) aufrufen
 - System auswählen
 - Autoupdate deaktivieren

#### ADB Shell aktivieren

 - Aufbauen einer Seriellen Verbindung
     - Cutecom hilft schnell über die grafische Benutzeroberfläche den richtigen USB Port zu finden.
     - Nach dem Verbinden steht in der untersten Zeile: Device Quectel RG520N-EU
     - Damit lässt sich identifizieren, ob man mit dem richtigen Gerät verbunden ist.

     - Mit picocom lässt sich gut eine Verbindung von der Console aus realisieren.
            - z.B. `sudo picocom /dev/ttyUSB3 -b 19200`

 - AT Commands absetzen
     - Mit `AT` <ENTER> lässt sich prüfen, ob die Verbindung funktioniert (OK muss zurück kommen)
     - Aktivieren der ADB Shell: `at+qcfg="usbcfg",0x2C7C,0x0801,1,1,1,1,1,1,0`
     - Neustart des Modems mit `at+cfun=1,1`

#### Persistente Konfiguration schreiben

ADB muss hierfür installiert sein.

Debian: `sudo apt install adb`

- ADB Shell mit `sudo adb shell` starten
- `/etc/config/.glbcfg` editieren (`vi /etc/config/.glbcfg`)
  - Neu: `ARC_USB_DONGLE_Apn=internet.telekom`
  - Neu: `ARC_USB_DONGLE_PinCode=1234`
    - Nur wenn SIM Karte über eine PIN verfügt.
  - Neu: `ARC_USB_DONGLE_IpType=3`
    - Ändert APN Typ auf IPv4v6 (1: IPv4 only 2: IPv6 only)
  - Neu: `ARC_PROJ_AutoFW_Enable=0`
    - Deaktiviert automatische Firmware updates
 - Nach einem Neustart sollte alles gehen
   - WICHTIG: Neustart muss durch Powercycle gemacht werden (Nicht über WebUI / ADB)


#### Telnet aktivieren

 - `vi /etc/init.post_boot.sh`
 - Ganz am Ende hinzufügen: `/usr/sbin/telnetd -l /bin/bash -p 2323`

Damit sollte alles abgeschlossen sein.

### Factory Reset

Der Factory Reset hat eine Besonderheit:
Nach einem Factory Reset in der Telekom Firmware muss das Gerät einmalig über die Web-UI neu gestartet werden.
Ansonsten sind in der `.glbcfg` Datei nicht die Gerätespezifischen einstellungen für den 5G Betrieb.


### AT Befehle

Eine Vollständige Referenz der Unterstützten Modems ist [hier](https://github.com/freifunk-darmstadt/projects/blob/7791afce28a0e62f9f75f33cc40e8f95cf303bb3/documents/telekom-5g/Quectel_RG50xQ%26RM5xxQ_Series_AT_Commands_Manual_V1.1.1_Preliminary_20201009.pdf).

| Befehl | Beschreibung |
| ------ | ------------ |
| `AT+CGDCONT?` | Dient der Abfrage der aktuellen APN Konfiguration, welche je nach zu nutzendem Provider abgefragt werden muss. |
| `at+cereg?` | Status Mobilfunkverbindung (`+CEREG: 0,0` - nicht registriert nicht versucht zu verbinden) |
| `at+cimi` | IMSI der SIM Karte |
| `at+CPIN="1234"` | PIN der SIM Karte eingeben |
| `AT+QENDC` | <cell-availability>,<net-availability>,<not_restricted>,<icon> |
| `AT+QENG="servingcell"` | Informationen über verwendete 4G/5G Aggregation anzeigen |
| `AT+QCAINFO` | Mögliche Aggregationsbänder |
| `AT+QSCAN=3,1` | Suche 4G / 5G Zellen in der Nähe (Alle Netze) |
| `AT+QENG="neighbourcell"` | Zeige Nachbarzellen (Aktuelles Netz) |
| `AT+QNWCFG="up/down"` | Aktueller Datendurchsatz (Uplink / Downlink |
| `AT+QNWCFG="lte_cell_id"` | Aktuelle 4G Cell-ID |
| `AT+QNWCFG="nr5g_cell_id"` | Aktuelle 5G Cell-ID |
| `AT+QNWCFG="data_path",1` | Reporting des aktuell verwendeten Datenträgers aktivieren |
| `AT+QNWCFG="data_path"` | Aktuell verweneten Datenträger abrufen |
| `AT+QNWPREFCFG="policy_band"` | Bandeinstellungen des Betreibers |
| `AT+QNWPREFCFG="nr5g_disable_mode"` | Zeige an ob 5G deaktiviert ist (1 Nur Standalone ; 2 nur Non-Standalone ; 3 Beides akriviert) |

### Verwendete und Mögliche Bänder

In folgendem Beispiel ist zu sehen, dass das Gerät Band 3 4G und Band 78 5G verwendet. Verfügbar sind allerdings noch andere Bänder.

```
bash-3.2# /data/t5g-at 
AT+QENG="servingcell"

+QENG: "servingcell","NOCONN"
+QENG: "LTE","FDD",262,01,2A54202,339,1300,3,5,5,5DC5,-75,-9,-46,5,10,40,-
+QENG: "NR5G-NSA",262,01,208,-94,9,-12,641760,78,11,1

OK
AT+QCAINFO

+QCAINFO: "PCC",1300,100,"LTE BAND 3",1,339,-76,-9,-47,3
+QCAINFO: "SCC",500,100,"LTE BAND 1",2,326,-83,-7,-54,7,0,-,-
+QCAINFO: "SCC",1444,50,"LTE BAND 3",2,155,-76,-9,-49,6,0,-,-
+QCAINFO: "SCC",641760,11,"NR5G BAND 78",208

OK

```

### Telnet Zugang

#### Install Telnet
```
opkg update; opkg install telnet-bsd
```

#### Telnet Zugriff

```bash
telnet 192.168.225.1 2323
```

Zum AT-Befehle Ausführen siehe [t5g-at-interface](https://github.com/freifunk-darmstadt/t5g-at-interface/)

Sollte das Modem doppelte Zeichen ausspucken, lokales echo deaktivieren:

```
ATE0
```