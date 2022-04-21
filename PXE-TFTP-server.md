1. Perform clean install of Ubuntu server
1. Install net-tools
1. Disable auto and unattended upgrades by sudo editing `/etc/apt/apt.conf.d/20auto-upgrades`
1. Install NFS using: `$ sudo apt-get install nfs-kernel-server`
1. Install TFTP using: `$ sudo apt-get install tftpd-hpa`
1. Configure UFW: 
    1. Edit `/etc/fstab`:
        ```
        LABEL=writable	/	 ext4	defaults	0 0
        LABEL=system-boot       /boot/firmware  vfat    defaults        0       1
        /dev/sda1	/mnt/usb	ext4	defaults	0	0
        /mnt/usb	/mnt/nfs	none	bind	0	0
        /mnt/usb	/tftpboot	none	bind	0	0
        ```
    1. Edit `/etc/exports`:
        ```
        /mnt/nfs	172.16.0.0/24(rw,sync,no_subtree_check,no_root_squash)
        ```
