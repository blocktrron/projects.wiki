# Installation

## Files required

Download requried files here: https://files.darmstadt.freifunk.net/s/56skjTqrm25dQqG

## Install OpenWrt

First you need to Install OpenWrt.

Set your Ethernet adapter to obtain a IP address via DHCP.

Access the router setup page at http://192.168.50.1 .

Complete the initial setup process as a `Wireless router` with `Dynamic IP` as the uplink type.

![Screenshot 2025-04-26 at 18-47-35 ASUS Wireless Router RT-AX52 - Quick Internet Setup](https://github.com/user-attachments/assets/699d6c7e-83d2-419d-a101-d566af37c468)
![Screenshot 2025-04-26 at 18-47-42 ASUS Wireless Router RT-AX52 - Quick Internet Setup](https://github.com/user-attachments/assets/f14f62e2-cf05-4460-be45-532bae2d5382)
![Screenshot 2025-04-26 at 18-47-48 ASUS Wireless Router RT-AX52 - Quick Internet Setup](https://github.com/user-attachments/assets/3a4f3394-9dbd-403b-bc12-72ae460de871)
![Screenshot 2025-04-26 at 18-48-00 ASUS Wireless Router RT-AX52 - Quick Internet Setup](https://github.com/user-attachments/assets/d2da03b9-59f6-4a06-94b0-411f0319ed6f)
![Screenshot 2025-04-26 at 18-48-21 ASUS Wireless Router RT-AX52 - Quick Internet Setup](https://github.com/user-attachments/assets/ce9c8ea8-352e-447f-891e-b8c0d125854d)


Navigate in the Left bar to `Administration`. Select in the Tabs on top `Firmware Upgrade`. At the bottom in small font you find the option `Manual Firmware Update`. Install the OpenWrt image ending in `.trx`.

![Screenshot 2025-04-26 at 18-48-47 ASUS Wireless Router RT-AX52 - Network Map](https://github.com/user-attachments/assets/acb36c72-693d-43a3-b676-4379a78400cf)
![Screenshot 2025-04-26 at 18-49-31 ASUS Wireless Router RT-AX52 - Firmware Upgrade](https://github.com/user-attachments/assets/4a2493dd-9e68-43c5-ae4f-cad5e8b14cc6)

The process was successful when you see this screen. It can take up to 1 minute to appear.

![Screenshot 2025-04-26 at 18-50-55 ASUS Wireless Router RT-AX52 - Firmware Upgrade](https://github.com/user-attachments/assets/d9e45b73-d217-4ed6-9b92-1f898326b566)


Wait for the device to reboot. This takes approximately 1 Minute.

## Install Gluon

Copy the gluon image to the device using scp. In the folder where the Gluon image is located, execute

`scp -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -O gluon-sysupgrade.bin root@192.168.1.1:/tmp/gluon-sysupgrade.bin`

Login in to the device using SSH

`ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@192.168.1.1`

Upgrade the device using sysupgrade

`sysupgrade -n /tmp/gluon-sysupgrade.bin`