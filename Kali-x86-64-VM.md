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
* Create a new VM guest in Vmware by following the instructions **HERE**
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
        `$ apt install open-vm-tools-desktop open-vm-tools`
        * Mount the linux *.iso that is in your VMWare installation folder
        `$ cp /media/cdrom0/VMwareTools-*.tar.gz /tmp/.`
        `$ cd /tmp`
        `$ tar -xzvf VMwareTools-*.tar.gz`
        `$ cd vmware-tools-distrib`
        `$ sudo ./vmware-install.pl`
        * Make sure that you specify yes when asked to overwrite /usr/bin/vmware-hgfsclient and /sbin/mount.vmhgfs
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

# Notes
* Useful tool to customize applications menu and make shortcuts from terminal commands - `$ sudo apt-get install alacarte`

# Useful websites
* https://www.kali.org/news/official-kali-linux-docker-images/
* https://gitlab.com/kalilinux/build-scripts/kali-docker
* https://medium.com/@airman604/installing-docker-in-kali-linux-2017-1-fbaa4d1447fe