# Monitor Mode

WLAN Karte von
  - Intel
  - Mediatek (Ohne RTS / CTS)

KEIN Qualcomm

Alternative: Mediatek WLAN USB Stick


## Monitor Mode starten

`wlp3s0` durch eigene NIC ersetzen.

```
sudo systemctl stop NetworkManager;
sudo systemctl stop wpa_supplicant.service;
sudo iw dev wlp3s0 set monitor none;
sudo ip l set dev wlp3s0 up;
sudo iw dev wlp3s0 set channel 44 HT20
```

## Monitor Mode Mitschneiden

Interface in Wireguard öffnen. 

### Nützliche Filter

ToDo

# On-Device WiFi Debugging

## Mediatek

### Debugfs

Mediatek wifi offers multiple files in debugfs which facilitate debug options

```
/sys/kernel/debug/ieee80211/phy0/mt76
```

