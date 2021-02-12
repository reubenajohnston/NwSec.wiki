<img src="https://user-images.githubusercontent.com/11320686/74439017-669eb180-4e39-11ea-8791-d85a1bc65c25.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74438968-47078900-4e39-11ea-8d33-d6acc3f0b554.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74439017-669eb180-4e39-11ea-8791-d85a1bc65c25.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74438968-47078900-4e39-11ea-8d33-d6acc3f0b554.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74439017-669eb180-4e39-11ea-8791-d85a1bc65c25.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74438968-47078900-4e39-11ea-8d33-d6acc3f0b554.png" width="50">
<img src="https://user-images.githubusercontent.com/11320686/74439017-669eb180-4e39-11ea-8791-d85a1bc65c25.png" width="50">

# Kali in VM
* Download the *.iso [here](https://www.kali.org/downloads)
* Create a new VM guest
    * Typically I create all VMs in separate folders that are within a top-level `VMs` folder on the host (e.g., `C:\VMs` or `/VMs`)
    * Recommend at least 30GB disk space, 4-8GB memory, 1x2 or 2x2 CPUsxCores
    * Set virtual network adapter to host-NAT
    * Specify USB3.0 controller
    * Set downloaded *.iso for Kali to mount in virtual dvd drive
* Boot the new Kali VM
    * Follow the OS install prompts
    * Set your root user password
    * When installation finishes, detach the *.iso from the virtual dvd drive and restart the VM
* In VM settings, Options tab, enable shared folder and specify the host folder to use
    * In Linux VMs, drive will be mounted in `/mnt/hgfs`
    * Typically, i create a folder on the host in the `VMs` folder named `shared` for this purpose
* `# apt-get update`
* `# apt-get upgrade`
* Install terminator `# apt-get install terminator`
<br/><img src="https://user-images.githubusercontent.com/11320686/74389117-39b3b580-4dcb-11ea-88d2-bb825042d1ec.png" width="100"><br/>
* Safely update /etc/passwd, /etc/shadow and /etc/group (mostly to create all the default groups) `# update-passwd`
* Install minicom using `# apt-get install minicom`
* Install gparted using `# apt-get install gparted`
* Install [[tftp]] server using `# apt-get install tftpd-hpa`
* Install Docker as described by [[Docker-On-Kali]]
* Snapshot your VM and name it "clean install"
* Create a user:
    * `$ useradd -m REPLACEME`
    * `$ passwd REPLACEME`
    * `$ usermod -aG sudo REPLACEME` (gives sudo privileges)
    * `$ usermod -aG dialout REPLACEME` (allows running minicom as a normal user by setting appropriate permissions for accessing /dev/ttyUSB* devices)
    * `$ usermod -s /bin/bash REPLACEME`
* Logout and log back in as your new user
* Disable sreen locker and power saver settings (it's a VM, let host OS do this)
    * Turn off screen locker in Settings, Session and Startup, Application Autostart tab
    * Configure Settings, Power Manager
        * On Display tab, set never blank, never put to sleep, and never switch off
        * On Security tab, set automatically lock the session to never and disable lock screen when going to sleep

## RPI4B development in Docker container
* RPI4B devices are running [[Noobs]] bootloader and [[Kali-RPI]] or [[Ubuntu-Server-RPI]] OS

## BPIR64 development in Docker container
* BPIR64 devices are running [[Uboot]] bootloader and [[OpenWrt]] OS

## APU4 development in Docker container
* APU4 devices are running [[Coreboot]] bootloader and [[OPNSense]] OS

# Useful websites
* https://www.kali.org/news/official-kali-linux-docker-images/
* https://gitlab.com/kalilinux/build-scripts/kali-docker
* https://medium.com/@airman604/installing-docker-in-kali-linux-2017-1-fbaa4d1447fe