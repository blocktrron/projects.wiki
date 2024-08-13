## Uplink
Im Keller sind zwei mal 100mbit DSL, jeweils ist ein Asus TUF AX4200 angeschlossen. Auf der anderen Straßenseite liegt Glasfaser, aber die Telekom macht probleme (afaik).
## Switche
In jeden Stockwerk ist ein 24-Port HP PoE Switch im Serverraum.
## APs
In jedem Stockwerk (außer Keller) sind vier Siemens WS-AP3610.
## Verkabelung
Die Dosen im Flur sind beschriftet.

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