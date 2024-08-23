## Uplink
Im Keller sind zwei mal 100mbit DSL, jeweils ist ein Asus TUF AX4200 angeschlossen. Auf der anderen Straßenseite liegt Glasfaser, aber die Telekom macht probleme (afaik).

## Switche
In jeden Stockwerk ist ein 24-Port HP PoE Switch im Serverraum.

### Zugang

Add VLAN interface on TUF (Offloader)

```bash
ip link add link lan1 name lan1.100 type vlan id 100
ip a add 10.10.10.5/24 dev lan1.100
```

Switch IPs:
```
10.10.10.10
10.10.10.20
10.10.10.30
10.10.10.40
10.10.10.50 - Serverraum / Kabuff / Wasserfilteranlage
10.10.10.60 - Keller Dist
10.10.10.70
10.10.10.80
10.10.10.90
```

Credentials:
```
ffda/ffda
Procurve null/123456
```

Redirect Webinterface:
```bash
ssh -L "8899:10.10.10.10:80" root@2a0f:3786:100:1013:ca7f:54ff:fe23:1ad8
```

You can open http://127.0.0.1:8899 in your local browser to access the Web-Interface

## APs
In jedem Stockwerk (außer Keller) sind vier Siemens WS-AP3610.
Darüber hinaus wurden in einige Räumen APs hinzugefügt, da in einigen Eckzimmern kein WIFI ankan. Die Zimmer mit einem installieren Router sind in der oberen Türecke mit einem Freifunk Darmstadt Aufkleber identifizierbar. Einige potentiell schlecht versorgten Zimmer wollten keinen WLAN router installiert bekommen. Einige Bewohner waren nicht anzutreffen.

## Verkabelung
Die Dosen im Flur sind beschriftet.
In den Zimmern von uns genutzte Dosen sind ebenfalls beschriftet.

## WiFi Channels

```
uci set gluon.wireless.preserve_channels=1; uci set wireless.radio0.channel='36'; uci set wireless.radio1.channel='1'; uci commit; wifi
```

```
uci set gluon.wireless.preserve_channels=1; uci set wireless.radio0.channel='40'; uci set wireless.radio1.channel='5'; uci commit; wifi
```

```
uci set gluon.wireless.preserve_channels=1; uci set wireless.radio0.channel='44'; uci set wireless.radio1.channel='9'; uci commit; wifi
```

```
uci set gluon.wireless.preserve_channels=1; uci set wireless.radio0.channel='48'; uci set wireless.radio1.channel='13'; uci commit; wifi
```