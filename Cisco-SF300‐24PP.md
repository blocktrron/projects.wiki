## To:do
Password ist immernoch cisco/cisco

Auf diesm Switch hier issues mit dem einfügen, mit anderen testen

## Picocom
```
sudo picocom --b 115200 /dev/ttyUSB0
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
switchport mode accsess
switchport access vlan 10
no sh
inter range fa12-24
switchport mode accsess
switchport access vlan 20
no sh
inter range gi1-4
switchport mode trunk
switchport trunk allowed vlan add all
no sh
interface vlan 100
no sh
ip address 10.1.0.10 /24
exit
exit
copy running-config startup-config
```
## Erklärung der Commands
`conf t` wechselt in den Konfigurationsmodus

`no password complexity enable` deaktiviert die Vorraussetzungen für Passwörter, dardurch ist das Passwort `Freifunk`möglich


