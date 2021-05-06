<img src="https://user-images.githubusercontent.com/11320686/74439017-669eb180-4e39-11ea-8791-d85a1bc65c25.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74438968-47078900-4e39-11ea-8d33-d6acc3f0b554.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/107850579-6da42b00-6dd1-11eb-9143-933596dcb00d.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74439017-669eb180-4e39-11ea-8791-d85a1bc65c25.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74438968-47078900-4e39-11ea-8d33-d6acc3f0b554.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/107850579-6da42b00-6dd1-11eb-9143-933596dcb00d.png" width="50"><img src="https://user-images.githubusercontent.com/11320686/74439017-669eb180-4e39-11ea-8791-d85a1bc65c25.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74438968-47078900-4e39-11ea-8d33-d6acc3f0b554.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/107850579-6da42b00-6dd1-11eb-9143-933596dcb00d.png" width="50">

# Kali in VM
* Prerequisites
    * Install Vmware Workstation or Fusion (software licensing and download available [here](https://jhu.onthehub.com/))
    * Download the latest, 64-bit Kali *.iso [here](https://www.kali.org/downloads)
* Create a new VM guest in Vmware by selecting File->New Virtual Machine
    * At the welcome dialog, select “Custom (advanced)” and click “Next”
    * Click “Next” on the choose virtual machine hardware compatibility (I always use the latest, e.g., Workstation 16.x, for hardware compatibility)
    * Select “I will install the operating system later” on the guest operating system installation dialog and click “Next”
    * Select “Linux” and “Debian 10.x 64-bit” on the select a guest operating system dialog and click “Next”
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
* Boot the new Kali VM
    * Follow the OS install prompts
        * Go through the steps to install Kali in the virtual machine
        * Select graphical install
        * Select your language (use English if you expect me to assist troubleshooting)
        * Select your location
        * Configure your keyboard
        * Configure your network
        * Configure your user/password
        * Configure your clock
        * Configure your entire disk using “Guided”
        * Partition the new disk (use all files in one partition option)
        * Write the changes to disk (must select Yes)
        * Choose default software collection
        * Install the GRUB bootloader to your partitioned device
    * When installation finishes, detach the *.iso from the virtual dvd drive and restart the VM
    * Install VMWare tools
        * Mount the linux *.iso that is in your VMWare installation folder
        `$ cp /media/cdrom0/VMwareTools-*.tar.gz /tmp/.`
        `$ cd /tmp`
        `$ tar -xzvf VMwareTools-*.tar.gz`
        `$ cd vmware-tools-distrib`
        `$ sudo ./vmware-install.pl`
        * Make sure that you specify yes when asked to overwrite /usr/bin/vmware-hgfsclient and /sbin/mount.vmhgfs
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
* As `su`, edit `/etc/apt/sources.list` to set it to use last snapshot (i.e., not rolling)
    ```
    # See https://www.kali.org/docs/general-use/kali-linux-sources-list-repositories/
    deb http://http.kali.org/kali kali-last-snapshot main contrib non-free
    # Additional line for source packages
    deb-src http://http.kali.org/kali kali-last-snapshot main contrib non-free
    ```
* As `su`, run an update
    * `# apt-get update`
* Disable sreen locker and power saver settings (it's a VM, let host OS do this)
    * Turn off screen locker in Settings, Session and Startup, Application Autostart tab
    * Configure Settings, Power Manager
        * On Display tab, set never blank, never put to sleep, and never switch off
        * On Security tab, set automatically lock the session to never and disable lock screen when going to sleep
* Shut the VM down, snapshot your VM, and name it "Clean install"

# Ubuntu Server in VM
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

# Create additional disks
* Create the device:
    * VM->Settings, Add new device
    * Specify Hard Disk and select next
    * Specify SCSI and select next
    * Specify Create a new virtual disk and select next
    * Specify the size (I typically use 50GB) and split the virtual disk into multiple files, then select next
    * Name the disk file <OS> <VER>-Docker and save it in the same directory as your VM (e.g., Kali 2020.3-docker) and select finish
    * Reboot the VM
* Prepare the partition
    * Run gparted to determine the device of the new disk ($ sudo gparted)
    * New device should be unallocated and the same size that was specified above (e.g., /dev/sdb)
    * Create a msdos partition table on the device using Device->Create Partition Table
    * Create a new ext4 partition on it using Partition->New and specify docker for Label, ext4 for File system
    * Select apply all operations (checkbox in toolbar)
    * Close gparted
* Your new partition will show up in /dev with a 1 appended to the device (e.g., /dev/sdb1)

# Applications
* Install Terminator `# apt-get install terminator`
<br/><img src="https://user-images.githubusercontent.com/11320686/74389117-39b3b580-4dcb-11ea-88d2-bb825042d1ec.png" width="100"><br/>
* Install minicom using `# apt-get install minicom`
* Install gparted using `# apt-get install gparted`
* Install [[tftp]] server using `# apt-get install tftpd-hpa`
* Install Docker as described by [[Docker-On-Kali]]

## RPI4B development in Docker container
* RPI4B devices are running [[Noobs]] bootloader and [[Kali-RPI]] or [[Ubuntu-Server-RPI]] OS

## BPIR64 development in Docker container
* BPIR64 devices are running [[Uboot]] bootloader and [[OpenWrt]] OS

## APU4 development in Docker container
* APU4 devices are running [[Coreboot]] bootloader and [[OPNSense]] OS

# Miscellaneous notes
* Create a user:
    * `# useradd -m REPLACEME`
    * `# passwd REPLACEME`
    * `# usermod -aG sudo REPLACEME` (gives sudo privileges)
    * `# usermod -aG dialout REPLACEME` (allows running minicom as a normal user by setting appropriate permissions for accessing /dev/ttyUSB* devices)
    * `# usermod -s /bin/bash REPLACEME`
* Remove a user:
    * `# userdel -r REPLACEME`
* Setup ssh for a user who provides you their id_rsa.pub:
    * `# mkdir /home/REPLACEME/.ssh/`
    * `# echo 'Replace this string with contents of id_rsa.pub' > /home/REPLACEME/.ssh/authorized_keys`
    * `# chown -R REPLACEME:REPLACEME /home/REPLACEME/.ssh`
    * `# chmod -R 0700 /home/REPLACEME/.ssh`
# Useful websites
* https://www.kali.org/news/official-kali-linux-docker-images/
* https://gitlab.com/kalilinux/build-scripts/kali-docker
* https://medium.com/@airman604/installing-docker-in-kali-linux-2017-1-fbaa4d1447fe