NS-Public vpn on Kali VM
To setup ns-public vpn:
$ sudo apt-get install openvpn
edit /etc/network/interfaces and add these lines:
allow-hotplug tap0
iface tap0 inet dhcp
Reload and restart networking:
$ sudo systemctl daemon-reload
$ sudo systemctl restart networking
Start openvpn manually:
$ sudo openvpn --config YOUROVPNFILENAME.ovpn
You should now see a tap0 device and you should be able to ping nodes on ns-public (e.g., 172.16.0.10)
