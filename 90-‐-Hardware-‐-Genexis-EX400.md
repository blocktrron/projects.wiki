## Installation

### Required Files

Download an [OpenWrt Factory Image](https://downloads.openwrt.org/releases/24.10.1/targets/ramips/mt7621/openwrt-24.10.1-ramips-mt7621-genexis_pulse-ex400-factory.bin) and the required Gluon sysupgrade image.

NOTE: Sysupgrade image prior official availablility is here: https://files.darmstadt.freifunk.net/s/jpSLnQiKWEXaYGy

### Procedure

1. Set your Device to have a static IP address in 192.168.1.0/24 which is not 192.168.1.1.

2. Press and hold the reset button while powering on the device. Wait until the Status LED is Orange and WPS LED green

![Screenshot From 2025-05-02 19-18-46](https://github.com/user-attachments/assets/8dd0d3c5-f081-46c3-ba40-e909393acf98)


3. Connect your Computer to the LAN port of the router.

4. Open a Browser and navigate to http://192.168.1.1/

![Screenshot From 2025-05-02 19-19-52](https://github.com/user-attachments/assets/7a320c6f-c8ce-4840-a0de-e156760b85df)


NOTE: The page might look slightly different depending on the version of the bootloader.

5. Upload the OpenWrt factory image and wait until the device displays the Confirmation Page.

![Screenshot From 2025-05-02 19-21-01](https://github.com/user-attachments/assets/60b38aa0-ace3-45e6-bd74-59b14cf15556)


6. Wait till the device has started OpenWrt. This usually takes around 2 minutes.

7. Upload the sysupgrade image using scp form your computer. Assuming your terminal is in the directory where the file is located named `gluon.bin`

```
scp -O -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null gluon.bin root@192.168.1.1:/tmp/gluon.bin
```

8. Flash the upgrade using sysupgrade. You can execute on a local terminal

```
ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@192.168.1.1 "/sbin/sysupgrade -n /tmp/gluon.bin"
```

The following message can be safely ignored.
```
Command failed: ubus call system sysupgrade { "prefix": "\/tmp\/root", "path": "\/tmp\/gluon.bin", "command": "\/lib\/upgrade\/do_stage2", "options": { "save_partitions": 1 } } (Connection failed)
```

9. Wait till Gluon is installed.



----------------------------------------------

```
scp -O -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null gluon.bin root@192.168.1.1:/tmp/gluon.bin && ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@192.168.1.1 "/sbin/sysupgrade -n /tmp/gluon.bin"
```
