## Uplink
Der Uplink geht über Vodafon DSL/Kabel (100mbit), das Modem liegt im EG Technikraum hinter dem Boiler. 

 - Telekom 5G Empfänger
Als Uplink ist zur redundanz ein Zyxel NR7302 5G NR im Einsatz.
Der Anschluss des 5G Empfängers erfolgt per Flachbandkabel vom Serverschrank (1. OG) zum Fenster raus. (Switch Port 24)

   - Neustarten über PoE Switch:
````bash
ssh -J ffda-oob root@ffda-oob-villa-tann
picocom -b 9600 /dev/ttyUSB1
Freifunk
reboot
# Ca. 5min Warten bis der Switch und das 5G Modem neu gestartet sind.
````

## Switche
In dem Serverschrank sind zwei Switche von uns, einmal mit und einmal ohne PoE.
Der Switch ohne POE ist inzwischen ausgeschaltet und nicht mehr im Einsatz. Da wir es sicherlich nicht wieder in den Einsatz bringen bleibt es als Ablagefläche für einen kleineren Switch (Welcher nicht uns gehört und für die Kammeras genutzt wird) liegen.
## APs
In der Villa Tann ist alles mögliche an APs verbaut, die meisten APs sind bei den Bewohner:innen in den Zimmern.
## Verkabelung
| Serverschrank-Buchse | Status | Raum | Notiz
| :-: | :-: | :-: | :-: |
| Net 2/2 | OK | 10
| Net 3/7 | OK | 11 | Neu angeschlossen -> 64295-20b399b5ee69-ap11
| --- | --- | 12 | Kein Zugang
| Net 2/4 | OK | 14 | 64295-tann-ap14-dose2-4
| Net 1/6 | OK | 15 |
| Net 2/6 | OK | 15 | 64295-tann-ap15-dose2-6
| --- | Fehlerhaft | R15 | zweite Dose im Raum
| --- | --- | 20 | Kein Zugang, Feedback vom Bewohner: Wlan gut!
| --- | --- | 21 | Kein Zugang
| Net 1/7 | Fehlerhaft | 22 |
| Net 1/8 | OK | 23 |
| --- | --- | 24 | Kein Zugang
| --- | --- | 25 (?) | Nicht nummeriertes Zimmer, vmtl. Abstellraum, Kein Zugang, evtl. über dieses Zimmer Zugang zur Satelitenschüssel bzgl. Outdoorrouter
| Serverschrank befindet sich hier | Durchgang; immer offen | Fluchttür, evtl. über diese Zugang zur Satellitenschüssel bzgl. Outdoorrouter
| --- | --- | 27 | Keine Dose im Raum |
| Net 1/11 | OK | 28 |
| --- | --- | 29 | Nicht verbunden(?)
| Net 2/16 | OK | 30 | 64295-tann-ap30-dose2-16 |
| Net 2/11 | OK | 31 | 

## Sonstiges
Hausschuhe mitnehmen, die Bewohner:innen mögen es nicht wenn man mit Straßenschuhen ins Zimmer geht.
