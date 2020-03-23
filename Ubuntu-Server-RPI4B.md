# Ubuntu Server on RPI
* Download images [here](https://ubuntu.com/download/raspberry-pi)
* Default image is setup correctly for ttyS0 and console
* network configuration via /etc/network/interfaces file requires ifupdown (e.g., kali uses this).  ubuntu server for rpi uses netplan and not ifupdown.  to switch it to ifupdown, use the instructions [here](https://askubuntu.com/questions/1031709/ubuntu-18-04-switch-back-to-etc-network-interfaces) to switch ubuntu server from netplan back to ifupdown