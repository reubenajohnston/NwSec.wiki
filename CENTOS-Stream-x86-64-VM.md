* Prerequisites
    * Install Vmware Workstation or Fusion (software licensing and download available [here](https://jhu.onthehub.com/))
    * Download the latest, 64-bit CENTOS Stream *.iso [here](https://www.centos.org/download/)
* Create a new VM guest in Vmware by following the instructions [here](VMWare)
* Boot the new CENTOS VM
    * Follow the OS install prompts
        * Go through the steps to install CENTOS in the virtual machine
        * Select "Install CentOS Stream 9" and press enter
        * Select your language (use English if you expect me to assist troubleshooting)
        * Select "sda" for installation destination and keep the default settings
        * Enable the root account and ssh for it (use a strong password)
        * Select "Begin Installation"
    * When installation finishes, detach the *.iso from the virtual dvd drive and restart the VM
* Install VMware tools as detailed [here](VMWare)
* Disable screen locker and power saver settings (it's a VM, let host OS do this)
* Shut the VM down, snapshot your VM, and name it "Clean install"

