Setzt automatisch die public ssh keys aus der jeweiligen gruppe.

```
uci set ffda-ssh-manager.settings.enabled='1'
uci set ffda-ssh-manager.settings.groups='ffda' 'refugees'
uci commit
gluon-reconfigure
# reboot
```
