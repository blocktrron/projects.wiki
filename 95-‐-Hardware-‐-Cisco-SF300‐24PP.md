## To:do
Password ist immernoch cisco/cisco

Auf diesm Switch hier issues mit dem einfügen, mit anderen testen

## Picocom
```
sudo picocom --b 19200 /dev/ttyUSB0
```
## Login
user: `cisco` password: `cisco`
` Please change your password from the default settings. Please change the password for better protection of your network. Do you want to change the password? `
`N`
## Config
Das einfügen:
```
conf t
no password complexity enable
line console
password Freifunk
line ssh
password Freifunk
exit
enable password Freifunk
vlan 10
vlan 20
interface range fa1-12
switchport mode access
switchport access vlan 10
no sh
exit
inter range fa12-24
switchport mode access
switchport access vlan 20
no sh
exit
inter range gi1-4
switchport mode trunk
switchport trunk allowed vlan add all
no sh
exit
exit
copy running-config startup-config y
```
```
interface vlan 100
no sh
ip address 10.1.0.10 /24
y
exit
```
## Erklärung der Commands
`conf t` wechselt in den Konfigurationsmodus

`no password complexity enable` deaktiviert die Vorraussetzungen für Passwörter, dardurch ist das Passwort `Freifunk`möglich.

`line console` geht in die Konfigurationseinstellungen für den Zugriff über Seriell.

`line ssh` macht das gleiche für SSH.

Mit `vlan 10`wird das VLAN 10 angelegt.

`interface range fa1-12` kann man die Ports FastEthernet1-12 auf einmal konfigurieren.

`switchport mode accsess` schaltet die Ports in den accsess modus.

`switchport access vlan 10`legt das VLAN 10 fest

`no sh`schaletet die Ports ein, `sh` würde die Ports ausschalten.

`switchport mode trunk`schaletet die Ports in den Trunk-Modus, damit kann man mehrere VLAN über ein Interface übertragen.
`switchport trunk allowed vlan add all` fügt alle VLANs dem Trunk hinzu

`interface vlan 100`legt ein Layer 3 VLAN an und geht in die Konfiguration für dieses.

`ip address 10.1.0.10 /24` legt die IPv4-Adresse für dieses Interface fest.

`copy running-config startup-config` kopiert die Konfiguration auf den Speicher