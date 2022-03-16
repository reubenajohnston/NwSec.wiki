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
        * Create x4 additional virtual network adapter and connect them to VMNet1 VLAN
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
    * Disable NetworkManager (it is installed by the desktop install above) using: `$ sudo systemctl disable NetworkManager`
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
    * `$ sudo apt-get install open-vm-tools open-vm-tools-desktop`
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
* Ensure that virtual networking for VMNet1 has the VMWare DHCP server disabled
* Setup target and infrastructure Ubuntu server VMs by following the two README.md files referenced [here](https://github.com/jhu-information-security-institute/NwSec/blob/master/config/README.md)



