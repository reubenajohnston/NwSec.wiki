* To access licensed VMware products, JHUISI students and faculty must first request a subscription from Chris Venghaus
    * You will receive an email with account information from `info@itacademy.brightspace.com`
    * Create an account and login to [itacademy.vmware.com/](https://itacademy.vmware.com/)
    * Use the site to download VMware products and activation details 
* VMware product documentation
    * [Website](https://docs.vmware.com/)
    * [Virtual networking concepts](https://www.vmware.com/content/dam/digitalmarketing/vmware/en/pdf/techpaper/virtual_networking_concepts.pdf)
* VMware product options
    * For PCs running Linux- or Windows-based host OS, install latest VMware Workstation ([docs](https://docs.vmware.com/en/VMware-Workstation-Pro))
    * For PCs running Apple-based host OS, install latest VMware Fusion ([docs](https://docs.vmware.com/en/VMware-Fusion))
    * MSSI-lab hosts a VMware VSphere server for creation of cloud-based VMs ([docs](https://docs.vmware.com/en/VMware-vSphere))

# Miscellaneous recommendations for VMware guests
    * Install VMware tools to enable copy/paste and support for shared folders between host/guest (see the `Installing and Upgrading VMware Tools` section of Workstation or `Installing and Using VMware Tools` section of Fusion user guide linked above)
    * Enable shared folder on the guest (see the `Shared Folders` section of Options) to copy files between host and guest (see `Using Shared Folders` section of Workstation or `Creating a Shared Virtual Machine in Fusion` section of Fusion user guide linked above)
    * Specify USB compatibility 3.0 for the guest VM USB controller (see `Configuring the USB Controller and Connecting USB Devices` of Workstation or `Configuring a USB Controller` of Fusion user guide linked above)
    * Descriptions for adding USB devices are also in the user guides (see `Connecting USB Devices to Virtual Machines
` of Workstation or `Connect and Disconnect USB Devices` of Fusion user guide linked above)
* When using multiple USB serial devices, it is not straightforward to have their settings persist; this process assumes a Windows 10 Host OS running VMware Workstation 15 and supports persistently naming of 4 USB-serial devices
    * Use Windows Device manager to specify COM port settings for each USB-serial device (in port settings->bits per second/data bits/parity/stop bits/flow control and in advanced port settings->COM port number)
    * In your Guest VM, create Serial port hardware devices for each and specify `Use physical serial port` and select the desired COMX port
    * The device mapping is: `Serial Port - /dev/ttyS0`, `Serial Port 2 - /dev/ttyS1`, `Serial Port 3 - /dev/ttyS2`, `Serial Port 4 - /dev/ttyS3`
