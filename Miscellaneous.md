# BrosTrend AC1L USB3.0 adapter setup for Linux
* Install the Realtek RTL8812 drivers
    * `$ sudo sh -c 'wget deb.trendtechcn.com/installer.sh -O /tmp/installer.sh && sh /tmp/installer.sh'`
# General wifi setup
* Adapter should be visible as wlan0 when running `$ sudo iwconfig`
* Switch wlan0 to monitor (or back to managed) mode using `$ sudo iwconfig wlan0 mode monitor` (or `$ sudo iwconfig wlan0 mode managed`)
* Enable wlan0 (or disable) using `$ sudo ifconfig wlan0 up` (or `$ sudo ifconfig wlan0 down`)
* Scan wifi networks using `$ sudo iwlist wlan0 scan`
* Connect to a network using:
    * `$ sudo iwconfig wlan0 essid NETWORK_NAME key s:WIRELESS_KEY`
    * Request an ip address using `$ sudo dhclient wlan0`
