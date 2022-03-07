* Prerequisites
    * Install Vmware Workstation or Fusion (software licensing and download available [here](https://jhu.onthehub.com/))
    * Download the latest, 64-bit Ubuntu server *.iso [here](https://ubuntu.com/download/server)
* Create a new VM guest in Vmware by selecting File->New Virtual Machine
    * At the welcome dialog, select “Custom (advanced)” and click “Next”
    * Click “Next” on the choose virtual machine hardware compatibility (I always use the latest, e.g., Workstation 16.x, for hardware compatibility)
    * Select “I will install the operating system later” on the guest operating system installation dialog and click “Next”
    * Select “Linux” and “Ubuntu 64-bit” on the select a guest operating system dialog and click “Next”
    * Name the VM and specify the disk location for storing it and click “Next”
        * Typically, I create all VMs in separate folders that are within a top-level `VMs` folder on the host (e.g., `C:\VMs` or `/VMs`)
    * Specify at least 2 processors and 1 core per processor on the processor configuration dialog and click “Next”
    * Specify at least “4096” GB of memory for the virtual machine and click “Next”
    * Specify Network Address Translation (NAT) for the network type and click “Next”
    * Specify LSI logic for the I/O controller type and click “Next”
    * Specify SCSI for the disk type and click “Next”
    * Create a new virtual disk on the select a disk type dialog and click “Next”
        * Recommend at least 30GB disk space
    * Name the disk file and specify the disk location for storing it and click “Next”
        * Typically, I create the virtual disks in the same folder as their corresponding VM 
    * Select “Customize Hardware”
        * Select “USB Controller” and change compatibility selection to USB 3.1
        * Select New CD/DVD (SATA) settings and specify
            * Connect at power on 
            * Use ISO image file and browse to your *.iso downloaded earlier
        * Close the Hardware dialog
    * Select finish
    * Put a description in the created VM (e.g., VM for JHU NwSec)
* Boot the new Ubuntu Server VM
    * Follow the OS install prompts
        * Go through the steps to install Ubuntu in the virtual machine
        * Select your language (use English if you expect me to assist troubleshooting)
        * Configure your keyboard
        * Configure your network
        * Configure proxy (likely you don't need one)
        * Configure Ubuntu archive mirror (leave as default)
        * Configure your entire disk using “Guided”
        * Configure your storage
        * Select continue to confirm destructive action
        * Setup your user profile
        * Select to install OpenSSH server
        * Skip installing featured server snaps
    * When installation finishes, detach the *.iso from the virtual dvd drive and restart the VM
    * Install a minimal desktop
        ```
        `$ sudo apt-get install lightdm tasksel net-tools inetutils-traceroute -y`
        `$ sudo tasksel install xubuntu-desktop`
        `$ sudo service lightdm start`
        ```
* Install VMWare tools
    * Mount the linux *.iso that is in your VMWare installation folder
        * On Kali, `$ cp /media/cdrom0/VMwareTools-*.tar.gz /tmp/.`
        * On Ubuntu, 
            ```
            `$ cp /media/<USER>/VMware\ Tools/VMwareTools-*.tar.gz /tmp/.`
            `$ cd /tmp`
            `$ tar -xzvf VMwareTools-*.tar.gz`
            `$ cd vmware-tools-distrib`
            `$ sudo ./vmware-install.pl`
            ```
        * Make sure that you specify yes when asked to overwrite /usr/bin/vmware-hgfsclient, /sbin/mount.vmhgfs, and /usr/bin/vmhgfs-fuse
    * Reboot the VM (now you can copy/paste from your host into the VM guest)
* Create a shared folder between the host and the VM for file transfers
    * VM->Settings
    * Select the Options tab
    * Select Shared Folders
    * Click Always enabled
    * Click Add and create a folder on your host PC for the share between the host and the VM
    * In Linux VMs, drive will be mounted in `/mnt/hgfs`
    * Typically, i create a folder on the host in the `VMs` folder named `shared` for this purpose
* As `su`, safely update /etc/passwd, /etc/shadow and /etc/group (mostly to create all the default groups) `# update-passwd`
* As `su`, edit `/etc/apt/sources.list` and enable all of the deb-src archives
* As `su`, run an update
    * `# apt-get update`
    * `# apt-get upgrade`
* Disable sreen locker and power saver settings (it's a VM, let host OS do this)
    * Turn off Screensaver and Lock Screen features in Settings, Screensaver
    * Configure Settings, Power Manager
        * On Display tab, Disable
        * On System tab, Deselect Lock screen when system is going to sleep
* Shut the VM down, snapshot your VM, and name it "Clean install"

# Custom VMNet1 network between x2 Ubuntu server VMs
All files mentioned below are in https://github.com/jhu-information-security-institute/NwSec/tree/master/config/network-ubuntu

* Create x7 additional network interfaces that are attached to VMnet1 and disable DHCP on VMnet1
* Copy the Ubuntu server VM to a second version
    * Name the original Ubuntu server 1
    * Name the copy Ubuntu server 2
* Copy etc_netplan_101_config.yaml to /etc/netplan/101_config.yaml on Ubuntu server 1
* Copy etc_netplan_99_config.yaml to /etc/netplan/99_config.yaml on Ubuntu server 2
* Install the netplan scripts on Ubuntu server 2 (i.e., run install.sh)
* Ensure that /etc/NetworkManager/NetworkManager.conf has the lines below
[ifupdown]
managed=false
* Use nmcli to query the ethernet mac addresses of Ubuntu server 1 and Ubuntu server 2
* Update etc_dhcp_dhcpd.conf in the dhcpsvr project based on your ethernet mac addresses from above
* Create docker containers for dnssvr and dhcpsvr on Ubuntu server 2
* Copy johntheripper.zip from our nwsec share on mssilab and place it into your Kali VM
    * Alter your attack Dockerfile to point to the johntheripper.zip

Boot order:
* Boot Ubuntu server 2
    * Start dnssvr (uses ens38, static ip) using: `$ docker start dnssvr`
    * Start dhcpsvr (uses ens39, static ip) using: `$ docker start dhcpsvr`
    * Configure dhcp assigned addresses by running the following commands (from repository config/network-ubuntu/netplan directory)
	* `# ./warmstart_netplan.sh -c 100_config.yaml`
    * Start other containers
* Boot Ubuntu server 1
    * Start desired containers
* Before shutting down Ubuntu server 2, run
    * `# ~/netplan/prepshutdown_netplan.sh`
    
Notes:
* If you lose dns in your Ubuntu VMs for internet sites, it is likely that your /etc/resolv.conf needs updating
    * Add your router's IP address as an additional nameserver on a new line in /etc/resolv.conf


