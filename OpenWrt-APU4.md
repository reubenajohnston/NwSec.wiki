# Prerequisites
* mSATA hard-disk (installed in mini-PCIE slot)
* Wifi adapter (installed in mini-PCIE slot)
* USB to serial adapter (this device is headless)
* x2 Kingston DataTraveler 100G3 USB3.0 16GB thumb drives (note: this device has compatibility issues with USB thumb drives and this one is confirmed to work)
* Wired ethernet connected to internet
* Wired ethernet connected to development machine
* Spare Wireless transceiver connected to development machine
# Install sequence (is a super PITA)
* Boot the APU4 with Debian installer on USB thumb drive
* Install Debian on the APU4 mSATA
* Boot Debian on the APU4 mSATA
* Build OpenWrt as described below
* Copy the generated openwrt-x86-64-combined-ext4.img.gz into OpenWrt using a USB thumb drive
* Extract the image and dd it to the mSATA device
* Power down the APU4 and boot it using a Debian live USB thumb drive
* Use parted to resize the root file system to the available remaining size of the mSATA drive
* Reboot the APU4
# Build OpenWrt
