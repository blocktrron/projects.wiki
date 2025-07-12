## Uplink
55 Empfänger (Outdoor im DG)
Passiv POE Adapter muss noch ergänzt werden, um aus der Ferne ein Reset ausführen zu können.

## Switche
- Mesh VLANs
  - 101
  - 102
  - 103
  - 201
  - 202
  - 203

### Q4
In Q4 ist einer der Cisco-Switche verbaut, Passwort und Username sind beides `cisco`. In der Konfiguration musste CDP und STP ausgeschaltet werden. An den Switch sind die Richtfunstrecken nach Q2 und das B Gebäude angebunden.

## OOB

Reboot 5G Empfänger:

```
ssh -J jump@oob-jumphost.darmstadt.freifunk.net,root@10.170.74.185
ip a a 192.168.225.20/24 dev eth0.1
telnet 192.168.225.1 2323
reboot # takes a while until the reboot begins and the telnet connection is closed
```

zum TUF:
```
ssh -J jump@oob-jumphost.darmstadt.freifunk.net,root@10.170.74.185 root@fe80::ca7f:54ff:fe78:b796%eth0.1
```

[Node mit USB zum switch in 116](https://meshviewer.darmstadt.freifunk.net/#!/de/map/98ded0dfda18):

```
ssh -J jump@oob-jumphost.darmstadt.freifunk.net,root@10.170.74.185,root@[fe80::ca7f:54ff:fe78:b796%%eth0.1] root@fd01:67c:2ed8:1002:9ade:d0ff:fedf:da18
picocom /dev/ttyUSB0 -b 115200
```

[Node mit USB zum switch in 104](https://meshviewer.darmstadt.freifunk.net/#!/de/map/44d4378bff98):

```
ssh root@64293-sb-44d4378bff98-switch-b104.nodes.ffda.io
picocom /dev/ttyUSB0 -b 115200
```

oob via TUF (sysupgrade, oob debuggen, ...):

```
ssh -J [2001:67c:2ed8:1002:ca7f:54ff:fe78:b796] fe80::9683:c4ff:fe3d:8504%br-wan
```



## APs
| MAC | Raum |
| ---- | ----- |
| 843497b6e22c | C216 |
| a0481c5546c5 | C217 |
| a0481c5653df | C118 |
| a0481c55849b | C117 |
| e83935f12d46 | C119 |
| 2c4138db0179 | C33-Infopoint |
| 7446a08d141d | C13 |
| 2c4138dbcbf9 | C15 |
| 2c4138dbfb24 | C26 |
| 984be1e8f2cd | C120 |
| 1458d0667273 | C219 |
| d88466872640 | C215 |
| d88466be4950 | Serverraum |

Gebäude C wurde am 11.7.2025 auf POE Geräte umgestellt. (Fast ausschließlich HP)

## Verkabelung
Gruselig. viele Dosen sind außer Funktion. 
Die genutzten Dosen haben teilweise nicht alle Adern funktionstüchtig.