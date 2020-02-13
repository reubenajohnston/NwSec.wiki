# Kali in VM
* Download the *.iso [here](https://www.kali.org/downloads)
* Install Kali 2020.1 64-bit into VMWare
    * Recommend 30GB disk space, 4-8GB memory, 1x2 or 2x2 CPUsxCores
    * Set your root user password
    * Set virtual network adapter to host-NAT
* Boot the new Kali VM
* `# apt-get update`
* `# apt-get upgrade`
* Install terminator `# apt-get install terminator`
<br/><img src="https://user-images.githubusercontent.com/11320686/74389117-39b3b580-4dcb-11ea-88d2-bb825042d1ec.png" width="100"><br/>
* Install minicom using `# apt-get install minicom`
* Install gparted using `# apt-get install gparted`
* Install Docker (see below set of instructions)
* Snapshot your VM and name it "clean install"
* `# adduser --home /home/REPLACEME REPLACEME`
* Logout and log back in as your new user
* Add the following line to `/etc/sudoers` using vi
<pre><code>
REPLACEME ALL=(ALL:ALL) ALL
</code></pre>
* Disable sreen locker and power saver settings (it's a VM, let host OS do this)
    * Turn off screen locker in Settings, Session and Startup, Application Autostart tab
    * Configure Settings, Power Manager
        * On Display tab, set never blank, never put to sleep, and never switch off
        * On Security tab, set automatically lock the session to never and disable lock screen when going to sleep

* Add your user to the `dialout` group using `$ usermod -a -G dialout REPLACEME`
    * This allows running minicom as a normal user by setting appropriate permissions for accessing /dev/ttyUSB* devices

# Install Docker on Kali
* `# cd /tmp`
* Add Docker PGP key: `# curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -`
* Configure Docker APT repository `$ echo 'deb [arch=amd64] https://download.docker.com/linux/debian buster stable' > /etc/apt/sources.list.d/docker.list`
* Update APT: `# apt-get update`
* Install Docker: `# apt-get install docker-ce`
* Test Docker was installed correctly: `$ docker run hello-world`

# Docker usage overview
* Start Docker: `$ systemctl start docker`
* Enable Docker automatically starting upon reboot: `$ systemctl enable docker`
* Pull a default docker container for kali: `$ sudo docker pull kalilinux/kali-linux-docker`
* Run the container: `$ docker run -t -i kalilinux/kali-linux-docker /bin/bash`
    * exit it using `$ exit`
    * containers are stored in `/var/lib/docker/containers`
* View the containers: `$ docker ps -a`
* Delete a container: `$ docker rm IMAGEID`

## RPI4B development in Docker container
* RPI4B devices are running [[Noobs]] bootloader and [[Kali-RPI]] or [[Ubuntu-Server]] OS

## BPIR64 development in Docker container
* BPIR64 devices are running [[Uboot]] bootloader and [[OpenWrt]] OS

## APU4 development in Docker container
* APU4 devices are running [[Coreboot]] bootloader and [[OPNSense]] OS

# References
* https://www.kali.org/news/official-kali-linux-docker-images/
* https://gitlab.com/kalilinux/build-scripts/kali-docker
* https://medium.com/@airman604/installing-docker-in-kali-linux-2017-1-fbaa4d1447fe