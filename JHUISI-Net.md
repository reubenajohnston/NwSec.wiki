<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436058-c7c38680-4e33-11ea-98be-972cc9c59468.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436058-c7c38680-4e33-11ea-98be-972cc9c59468.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436058-c7c38680-4e33-11ea-98be-972cc9c59468.jpg" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74436085-d3af4880-4e33-11ea-97a9-96fefc6a372c.jpg" width="50">

# Major Hardware
* [[BPI-R64]] - Banana-Pi router board with MediaTek MT7622 Cortex A53 Quad-Core processor
* [[APU4]] - APU4 router board with AMD Embedded G series GX-412TC, 1 GHz quad Jaguar core processor
* [[RPI4B]] - Raspberry pi board with Broadcom BCM2711, Quad core Cortex-A72 processor
* [[GSS108E]] - 8-port Smart Managed Gigabit ethernet switch

# Operating Systems
* [[OpenWrt]] - for the BPI-R64s and APU4s
* [[Ubuntu-Server]] - for the RPI4bs

# Support Hardware
* Mobile cart with surge protection and appropriate shelving
* USB3.0 Hub (we need one with a lot of ports!)
* [[FTDI-USB-Serial]] - used for BPI-R64s and RPI4Bs
* [[SiLabs-USB-Serial]] - used for APU4s
* USB micro-SD reader
* USB to gigabit ethernet adapters
* USB flash drive (APU4s specifically need Kingston DataTraveler 100 G3 series)
* 6 Port USB Charging Station (for powering the RPI4Bs)
* [[Custom 12VDC-8A-Power]] setup shared between the APU4s and the BPI-R64s
# Addresses
* NS-UBNT18LTS-OVPN
  * External Network:
    * FQDN: netsec.isi.jhu.edu
    * IP: 128.220.249.5/28	
    * GW: 128.220.249.1
  * Internal Network:
    * FQDN: ovpn.netsec.isi.jhu.edu
    * Name: ovpn
    * IP: 172.16.0.1
* [NS-UBNT18LTS-WWWDMZ](WWWDMZ)
  * External Network:
    * FQDN: netsec.isi.jhu.edu
    * IP: 128.220.249.6/28
    * GW: 128.220.249.1
    * DNS: 127.0.0.53
    * SM: 128.220.249.0/28
* [NS-DEB-SELKSDMZ](SELKS-SIEM)
  * External Network:
    * FQDN: netsec.isi.jhu.edu
    * IP: 128.220.249.14/28
    * GW: 128.220.249.1
    * DNS: 127.0.0.53
    * SM: 128.220.249.0/28
  * Internal Network:
    * IP: 172.16.0.20
* NS-UBNT18LTS-DHCP
  * Internal Network:
    * FQDN: dhcp.netsec.isi.jhu.edu
    * Name: dhcp
    * IP: 172.16.0.5
* NS-UBNT18LTS-DNS
  * Internal Network:
    * FQDN: dns.netsec.isi.jhu.edu
    * Name: dns
    * IP: 172.16.0.10
* NS-UBNT18LTS-CA
  * Internal Network:
    * FQDN: ca.netsec.isi.jhu.edu
    * Name: ca
    * IP: 172.16.0.15
* openwrt-blue APU4 router
  * Internal Network:
    * FQDN: openwrt-blue.netsec.isi.jhu.edu
    * Name: openwrt-blue
    * IP: 172.16.0.16
* NS-UBNT18LTS-KDC
  * Internal Network:
    * FQDN: kdc.netsec.isi.jhu.edu
    * Name: kdc
    * IP: 172.16.0.30


