# Connect via seriel cable to switch

# CLI

````bash
picocom /dev/ttyUSB0 -b 19200

# Username: cisco
# Password: cisco


# define all available VLANs

config
vlan database
vlan 99
vlan 100
vlan 110
end


# Zuweisung einer Range von Ports zu einem VLAN
interface range FE 1-12
switchport mode access
switchport access vlan 100
end

# Zuweisung einer Range von Ports zu einem VLAN
interface range FE 13-24
switchport mode access
switchport access vlan 110
end


# Zuweisung der Gigabit Ports für Offloader und Uplink auf eigenes VLAN
interface range GE 1-2
switchport mode access
switchport access vlan 99
end

# Zuweisung der TRUNK Ports an alle VLANs
interface range GE 3-4
switchport mode trunk
switchport trunk allowed vlan add all
end






````
