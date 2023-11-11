```
qcsuper --usb-modem /dev/ttyUSB0 --pcap-dump /tmp/wireshark.pcap  --reassemble-sibs --decrypt-nas --include-ip-traffic
```

```
AT+QCFG="dbgctl",1
```