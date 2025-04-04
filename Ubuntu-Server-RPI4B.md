# Ubuntu Server on RPI
* Download images [here](https://ubuntu.com/download/raspberry-pi)
* Use dd to image the sdcard (e.g., `# dd if=ubuntu-18.04.4-preinstalled-server-arm64+raspi3.img of=/dev/sdX status=progress; sync;`, where X is the number for your device)
* Default image is setup correctly for ttyS0 and console
* Attach the UART and connect your development VM using Minicom  (see details on [[RPI4B]] and [[Kali-RPI4B]])
* Insert the sdcard and power on the RPI
* Default credentials to login are: `ubuntu, ubuntu`
* network configuration via /etc/network/interfaces file requires ifupdown (e.g., kali uses this) and by default, ubuntu server for rpi uses netplan and not ifupdown
    * To switch it to ifupdown, use the instructions [here](https://askubuntu.com/questions/1031709/ubuntu-18-04-switch-back-to-etc-network-interfaces) to switch ubuntu server from netplan back to ifupdown

# Programming instructions
1. Download and copy this [latest ubuntu rpi image](https://ubuntu.com/download/raspberry-pi) to the VM and cd into the directory with it
1. Confirm the file is in your current directory
    <pre><code>
    $ ls ubuntu-24.04.2-preinstalled-desktop-arm64+raspi.img.xz
    </code></pre>
1. (Optional step, as you can dd the compressed image later) Extract the image 
`$ unxz ubuntu-24.04.2-preinstalled-desktop-arm64+raspi.img.xz`
1. Verify it extracted
    <pre><code>
    $ ls ubuntu-24.04.2-preinstalled-desktop-arm64+raspi.img
    </code></pre>
1. Plug in your sd-card into the USB reader and attach it to the VM
1. Identify the block device for your sd-card (SIZE should be close to your SD card size, my sd-card is 64GB and was /dev/sdc)
    <pre><code>
    $ lsblk -p
    NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
    /dev/sda      8:0    0    50G  0 disk 
    ├─/dev/sda1   8:1    0    42G  0 part /
    ├─/dev/sda2   8:2    0     1K  0 part 
    └─/dev/sda5   8:5    0     8G  0 part [SWAP]
    /dev/sdc      8:32   1  59.5G  0 disk 
    ├─/dev/sdc1   8:33   1 122.1M  0 part 
    └─/dev/sdc2   8:34   1  58.6G  0 part 
    /dev/sdd      8:48   1  57.8G  0 disk 
    └─/dev/sdd1   8:49   1  57.8G  0 part /media/kali/TRAVELER1
    /dev/sr0     11:0    1  1024M  0 rom  
    </code></pre>
1. Don't worry if there are existing logical partitions on your device, you will clear them in the next command
1. Write the image to the sd-card using dd (have the block size be at least half of the max speed!)
    <pre><code>
    $ sudo dd if=ubuntu-24.04.2-preinstalled-desktop-arm64+raspi.img of=/dev/sdc status=progress bs=16M && sync
    </code></pre>
    * If the image is compressed via xz, then use something like:
        <pre><code>
        $ xzcat ~/Downloads/ubuntu-24.04.2-preinstalled-desktop-arm64+raspi.img.xz | sudo dd of=/dev/sdd status=progress bs=32M && sync
        </code></pre>
1. Mount the first logical partition to edit cmdline.txt and config.txt
`$ sudo mount /dev/sdc1 /mnt`
1. Edit /mnt/cmdline.txt and make sure the following are present
`console=ttyS0,115200 console=tty1 fsck.repair=yes`
zswap.enabled=1 zswap.zpool=z3fold zswap.compressor=zstd multipath=off dwc_otg.lpm_enable=0 console=tty1 root=LABEL=writable rootfstype=ext4 rootwait fixrtc quiet splash
1. Edit /mnt/config.txt and make sure the following line is present
`enable_uart=1`
1. Unmount the first logical partition
`$ sudo umount /mnt`
1. Eject the sd-card before you remove it
`$ sudo eject /dev/sdc`
1. Attach the FTDI-USB-Serial cable to your RPI4's UART0 and attach the USB to your PC (see https://github.com/jhu-information-security-institute/NwSec/wiki/RPI4B for wiring); attach the device to your VM and it should be /dev/ttyUSB0
1. Open minicom on /dev/ttyUSB0; Settings should be 115200,8N1,No,No
`$ sudo minicom -D /dev/ttyUSB0`
![Kali Linux 2020 1-2020-02-24-15-33-46](https://user-images.githubusercontent.com/11320686/76173809-04577900-6179-11ea-8057-b28851af3eec.png)

# Basic setup
1. Insert the sd-card into the RPI4
1. Power on the RPI4
1. First boot could be slower if the sd card is large and needs to be resized
1. Wait for the RPI4 to boot and login with `ubuntu`, `ubuntu`, [source](https://www.kali.org/docs/introduction/default-credentials)
1. Setup networking (see the section below)
1. Edit /etc/apt/sources.list and change from kali-rolling to kali-last-snapshot
1. Run an update sequence
    <pre><code>
    $ sudo apt-get update
    </code></pre>
1. Get the ip address of your rpi
`$ ifconfig`
1. openssh-server should be already installed, and you can SSH into the RPI4 by using its ip address, e.g., `$ ssh root@ipaddressofpihere`
1. login using a KVM and disable Screensaver and Lock Screen from the Screensaver Preferences
1. Disable Display power management in Power Manager
1. install terminator
` $ sudo apt-get install -y terminator`

* Default credentials to login are: `ubuntu, ubuntu`