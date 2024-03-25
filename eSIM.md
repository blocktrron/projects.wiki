# Types of SIM Cards

![eSIM-1](https://github.com/freifunk-darmstadt/projects/assets/16539439/df2ca60a-a345-4ca5-9697-e9dd7e7cdfff)

# Architectures

## M2M eSIM

 - Not commonly used

## Consumer eSIM

 - QR Code (Typically)
 - Can be encoded by other means

![image](https://github.com/freifunk-darmstadt/projects/assets/16539439/7eb44bc5-cdaf-4af8-9241-10eafe690d87)

## IoT eSIM

 - Successor to M2M
 - Allows remote provisioning

# eSIM with Quectel modems

## Precautions
Modem will kick down the SIM card once profiles are swapped. Ensure SIM Recovery is activated:

```
AT+QCFG="siminvalirecovery",1,5,255
AT+CFUN=1,1
```

## Use lpac

```
export APDU_INTERFACE=/usr/lib/lpac/libapduinterface_at.so
export AT_DEVICE=/dev/ttyUSB3
export HTTP_INTERFACE=/usr/lib/lpac/libhttpinterface_curl.so
```


# Links

 - Specifications: https://www.gsma.com/esim/esim-specification/
 - eSIM Camp 2023: https://media.ccc.de/v/camp2023-57190-demystifying_esim_technology