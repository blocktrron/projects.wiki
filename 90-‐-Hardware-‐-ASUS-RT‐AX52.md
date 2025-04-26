# Installation

## Files required

Download requried files here: https://files.darmstadt.freifunk.net/s/56skjTqrm25dQqG

## Install OpenWrt

First you need to Install OpenWrt.

Set your Ethernet adapter to obtain a IP address via DHCP.

Access the router setup page at http://192.168.50.1 .

Complete the initial setup process as a `Wireless router` with `Dynamic IP` as the uplink type.

Once the initial setup process is completed, Install the OpenWrt image ending in `.trx`.

Wait for the device to reboot. This takes approximately 1 Minute.

## Install Gluon

Copy the gluon image to the device using scp. In the folder where the Gluon image is located, execute

`scp -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -O gluon-sysupgrade.bin root@192.168.1.1:/tmp/gluon-sysupgrade.bin`

Login in to the device using SSH

`ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null root@192.168.1.1`

Upgrade the device using sysupgrade

`sysupgrade -n /tmp/gluon-sysupgrade.bin`