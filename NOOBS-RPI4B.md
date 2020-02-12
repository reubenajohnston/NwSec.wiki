* [Documentation](https://www.raspberrypi.org/documentation/installation/noobs.md)
    * [Installing OS images using Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)
* [Source](https://github.com/raspberrypi/noobs/blob/master/README.md) (also has more documentation)

# Install
1. Download [NOOBS full](http://www.raspberrypi.org/downloads/) ([docs](http://www.raspberrypi.org/help/noobs-setup/) and [wiki](https://github.com/raspberrypi/noobs/blob/master/README.md))
1. Use gparted to format sd card as FAT32 `$ sudo apt-get install gparted`
1. Extract NOOBS full contents from zip to sd card ([reference](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md))
    1. Mount the sd card and cd into the top-level directory of it
    1. Unzip the contents of the zip
1. Extract any other operating systems into the os directory (e.g., Kali)
1. Boot the rpi with the sd card and install the desired os