# Notes for Kali VM version
* To enable promiscuous mode use `$ sudo ifconfig eth0 promisc`
    * You should see a new PROMISC flag appear with the adapter when you query its settings with `$ ifconfig eth0`
<pre><code>
eth0: flags=4419&lt;UP,BROADCAST,RUNNING,<b>PROMISC</b>,MULTICAST&gt;  mtu 1500
        inet 192.168.237.132  netmask 255.255.255.0  broadcast 192.168.237.255
        inet6 fe80::20c:29ff:fe06:8b7b  prefixlen 64  scopeid 0x20<link>
        ether 00:0c:29:06:8b:7b  txqueuelen 1000  (Ethernet)
        RX packets 1059006  bytes 71631724 (68.3 MiB)
        RX errors 0  dropped 98  overruns 0  frame 0
        TX packets 285  bytes 46558 (45.4 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
</code></pre>
    * When promiscuous mode is set on any virtual adapter in the VMnet1 host only LAN, traffic from all other virtual adapters on the LAN are mirrored to the one set to promiscuous mode

# Useful sites
* [website](https://www.wireshark.org/)
* [download](https://www.wireshark.org/download.html) (tool and documentation)