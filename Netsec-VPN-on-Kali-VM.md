# NS-Public vpn on Kali VM
* To setup ns-public vpn, ensure that your VM has Internet connectivity
* Install openvpn using: `$ sudo apt-get install openvpn`
* Next, edit `/etc/network/interfaces` and add these lines:
    <code>
    allow-hotplug tap0
    iface tap0 inet dhcp
    </code>
* Reload and restart networking using `$ sudo systemctl daemon-reload && sudo systemctl restart networking`
* Start openvpn manually using: `$ sudo openvpn --config YOUROVPNFILENAME.ovpn`

You should now see a tap0 device and you should be able to ping nodes on ns-public (e.g., 172.16.0.10)
