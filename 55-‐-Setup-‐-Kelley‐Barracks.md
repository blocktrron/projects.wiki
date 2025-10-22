## Q Gebäude
Falls in Q1 mehrere APs ausfallen, Switch neustarten und auf Hitzeproblem hinweisen. (Heizung läuft die ganze Zeit.)

## Uplink
 - Telekom 5G Empfänger im Gebäude 4165 3.OG
 - Neustarten über PoE Switch:
````bash
ssh -J jump@oob-jumphost.darmstadt.freifunk.net root@10.170.74.210
picocom -b 9600 /dev/ttyUSB1
admin
vqfpnjEMbb5NpiMSPjPm
set port inlinepower ge.1.41 admin off
# wait a few seconds
# see that it's off
show port inlinepower ge.1.41
set port inlinepower ge.1.41 admin auto
# check that it's back on
show port inlinepower ge.1.41
# Ca. 5min Warten bis der der Telekom 5G Empfänger neu gestartet ist.
````


## Switche

```
ssh -J jump@oob-jumphost.darmstadt.freifunk.net root@10.170.74.4
ip a a 192.168.82.5/24 dev eth0.1
ssh admin@192.168.82.36
```

- 192.168.82.30: Pforte
- 192.168.82.31: kelley-lb-sw1
- 192.168.82.32: kelley-b4163-sw1
- 192.168.82.34: kelley-b4164-sw1
- 192.168.82.35: kelley-b4164-sw2
- 192.168.82.36: kelley-b4165-sw1
- 192.168.82.38: kelley-b4166-sw1

### kelley-b4165-sw1
````
show vlan
 VLAN: 1		 NAME: DEFAULT VLAN
 VLAN Type: Default
 Egress Ports 
None.
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 82		 NAME: management
 VLAN Type: Permanent
 Egress Ports 
ge.1.12, ge.1.41, ge.1.43, ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
ge.1.45-46

 VLAN: 201		 NAME: lb-sw1 wwan 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 202		 NAME: b4163-sw1 wwan 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.41, ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 203		 NAME: b4163-sw2 wwan 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 204		 NAME: b4164-sw1 wwan 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 205		 NAME: b4164-sw2 wwan 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 206		 NAME: b4165-sw1 wwan 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.12, ge.1.41, ge.1.43, ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
ge.1.41, ge.1.43

 VLAN: 207		 NAME: b4165-sw2 wwan 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 208		 NAME: b4166-sw1 wwan 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 209		 NAME: b4166-sw2 wwan 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 301		 NAME: lb-sw1 client 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 302		 NAME: b4163-sw1 client 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 303		 NAME: b4163-sw2 client 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 304		 NAME: b4164-sw1 client 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 305		 NAME: b4164-sw2 client 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 306		 NAME: b4165-sw1 client 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.12, ge.1.43, ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
ge.1.12

 VLAN: 307		 NAME: b4165-sw2 client 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 308		 NAME: b4166-sw1 client 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 309		 NAME: b4166-sw2 client 1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 400		 NAME: lb-sw1 mesh1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 401		 NAME: lb-sw1 mesh2
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 402		 NAME: lb-sw1 mesh3
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 430		 NAME: b4163-sw1 mesh1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 431		 NAME: b4163-sw1 mesh2
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 432		 NAME: b4163-sw1 mesh3
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 433		 NAME: b4163-sw1 mesh4
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 434		 NAME: b4163-sw1 mesh5
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 435		 NAME: b4163-sw2 mesh1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 436		 NAME: b4163-sw2 mesh2
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 437		 NAME: b4163-sw2 mesh3
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 440		 NAME: b4164-sw1 mesh1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 441		 NAME: b4164-sw1 mesh2
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 442		 NAME: b4164-sw1 mesh3
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 443		 NAME: b4164-sw1 mesh4
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 444		 NAME: b4164-sw1 mesh5
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 445		 NAME: b4164-sw2 mesh1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 446		 NAME: b4164-sw2 mesh2
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 447		 NAME: b4164-sw2 mesh3
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 450		 NAME: b4165-sw1 mesh1
 VLAN Type: Permanent
 Egress Ports 
ge.1.1-9, ge.1.43, ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
ge.1.1-9

 VLAN: 451		 NAME: b4165-sw1 mesh2
 VLAN Type: Permanent
 Egress Ports 
ge.1.11, ge.1.13-19, ge.1.43, ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
ge.1.11, ge.1.13-19

 VLAN: 452		 NAME: b4165-sw1 mesh3
 VLAN Type: Permanent
 Egress Ports 
ge.1.21-29, ge.1.43, ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
ge.1.21-29

 VLAN: 453		 NAME: b4165-sw1 mesh4
 VLAN Type: Permanent
 Egress Ports 
ge.1.43, ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 454		 NAME: b4165-sw1 mesh5
 VLAN Type: Permanent
 Egress Ports 
ge.1.43, ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 455		 NAME: b4165-sw2 mesh1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 456		 NAME: b4165-sw2 mesh2
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 457		 NAME: b4165-sw2 mesh3
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 460		 NAME: b4166-sw1 mesh1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 461		 NAME: b4166-sw1 mesh2
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 462		 NAME: b4166-sw1 mesh3
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 463		 NAME: b4166-sw1 mesh4
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 464		 NAME: b4166-sw1 mesh5
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 465		 NAME: b4166-sw2 mesh1
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 466		 NAME: b4166-sw2 mesh2
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 467		 NAME: b4166-sw2 mesh3
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 499		 NAME: mesh offloader
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 500		 NAME: lb-sw1 richtfunk ge.1.33
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 501		 NAME: lb-sw1 richtfunk ge.1.34
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 502		 NAME: lb-sw1 richtfunk ge.1.35
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 503		 NAME: lb-sw1 richtfunk ge.1.36
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 510		 NAME: b4163-sw1 richtfunk ge.1.33
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 511		 NAME: b4163-sw1 richtfunk ge.1.34
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 512		 NAME: b4163-sw1 richtfunk ge.1.35
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 513		 NAME: b4163-sw1 richtfunk ge.1.36
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 520		 NAME: b4163-sw2 richtfunk ge.1.33
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 521		 NAME: b4163-sw2 richtfunk ge.1.34
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 522		 NAME: b4163-sw2 richtfunk ge.1.35
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 523		 NAME: b4163-sw2 richtfunk ge.1.36
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 530		 NAME: b4164-sw1 richtfunk ge.1.33
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 531		 NAME: b4164-sw1 richtfunk ge.1.34
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 532		 NAME: b4164-sw1 richtfunk ge.1.35
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 533		 NAME: b4164-sw1 richtfunk ge.1.36
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 540		 NAME: b4164-sw2 richtfunk ge.1.33
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 541		 NAME: b4164-sw2 richtfunk ge.1.34
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 542		 NAME: b4164-sw2 richtfunk ge.1.35
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 543		 NAME: b4164-sw2 richtfunk ge.1.36
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 550		 NAME: b4165-sw1 richtfunk ge.1.33
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 551		 NAME: b4165-sw1 richtfunk ge.1.34
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 552		 NAME: b4165-sw1 richtfunk ge.1.35
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 553		 NAME: b4165-sw1 richtfunk ge.1.36
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 560		 NAME: b4165-sw2 richtfunk ge.1.33
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 561		 NAME: b4165-sw2 richtfunk ge.1.34
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 562		 NAME: b4165-sw2 richtfunk ge.1.35
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 563		 NAME: b4165-sw2 richtfunk ge.1.36
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 570		 NAME: b4166-sw1 richtfunk ge.1.33
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 571		 NAME: b4166-sw1 richtfunk ge.1.34
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 572		 NAME: b4166-sw1 richtfunk ge.1.35
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 573		 NAME: b4166-sw1 richtfunk ge.1.36
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 580		 NAME: b4166-sw2 richtfunk ge.1.33
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 581		 NAME: b4166-sw2 richtfunk ge.1.34
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 582		 NAME: b4166-sw2 richtfunk ge.1.35
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

 VLAN: 583		 NAME: b4166-sw2 richtfunk ge.1.36
 VLAN Type: Permanent
 Egress Ports 
ge.1.45-46
 Forbidden Egress Ports 
None.
 Untagged ports 
None.

````

## APs
Üblicherweise sind die Router auf dem Flur installiert. Im Bereich der Gemeinschafträume (Bibliothek, Unterrichtsräume) sind auch Geräte in den Räumen aufgehangen worden.

## Verkabelung
Zwischen den Gebäuden wird Glasfaser genutzt.
Innerhalb der Gebäude Hausverkabelung.
Die Ursprünglich angeforderte Verkabelung auf den Dachboden, um von dort Richtfunk zu machen wurde nie umgesetzt.

## Serverräume sind an einem großen Freifunkaufkleber zu erkennen.