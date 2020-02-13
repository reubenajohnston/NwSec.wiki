# Trivial File Transfer Protocol (TFTP)
* Server install is `$ sudo apt-get install tftpd-hpa`
* Client install is `$ sudo apt-get install tftp-hpa`
* Start the server using `$ sudo systemctl start tftpd-hpa`
* Restart the server using `$ sudo systemctl restart tftpd-hpa`
* Query the status using `$ sudo systemctl status tftpd-hpa`
* Stop the server using `$ sudo systemctl stop tftpd-hpa`
* Default settings are in `/etc/default/tftpd-hpa`
<pre><code>
# /etc/default/tftpd-hpa

TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/srv/tftp"
TFTP_ADDRESS="0.0.0.0:69"
TFTP_OPTIONS="--secure"
</code></pre>