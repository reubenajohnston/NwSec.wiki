# Kali in VM
* Download the *.iso [here](https://www.kali.org/downloads)
* Create a new VM guest
    * Typically I create all VMs in separate folders that are within a top-level `VMs` folder on the host (e.g., `C:\VMs` or `/VMs`)
    * Recommend 30GB disk space, 4-8GB memory, 1x2 or 2x2 CPUsxCores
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
* Install minicom using `# apt-get install minicom`
* Install gparted using `# apt-get install gparted`
* Install Docker (see below set of instructions)
* Snapshot your VM and name it "clean install"
* `# adduser --home /home/REPLACEME REPLACEME`
* Add the following line to `/etc/sudoers` using vi
<pre><code>
REPLACEME ALL=(ALL:ALL) ALL
</code></pre>
* Logout and log back in as your new user
* Add your user to the `dialout` group using `$ usermod -a -G dialout REPLACEME`
    * This allows running minicom as a normal user by setting appropriate permissions for accessing /dev/ttyUSB* devices
* Disable sreen locker and power saver settings (it's a VM, let host OS do this)
    * Turn off screen locker in Settings, Session and Startup, Application Autostart tab
    * Configure Settings, Power Manager
        * On Display tab, set never blank, never put to sleep, and never switch off
        * On Security tab, set automatically lock the session to never and disable lock screen when going to sleep

# Install Docker on Kali
* `# cd /tmp`
* Add Docker PGP key: `# curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -`
* Configure Docker APT repository `$ echo 'deb [arch=amd64] https://download.docker.com/linux/debian buster stable' > /etc/apt/sources.list.d/docker.list`
* Update APT: `# apt-get update`
* Install Docker: `# apt-get install docker-ce`
* Test Docker was installed correctly: `$ docker run hello-world`

# Docker usage overview
* Start and enable docker
    * Start it using `$ systemctl start docker`
    * Enable Docker automatically starting upon reboot using `$ systemctl enable docker`
* Create, view, and delete containers
    * Pull a default docker container for kali using `$ sudo docker pull kalilinux/kali-linux-docker`
    * View the containers: `$ docker ps -a`
        * Containers are stored in `/var/lib/docker/containers`
    * Delete a container: `$ docker rm IMAGEID`
* Run or attach to running containers
    * Run a container using `$ docker run kalilinux/kali-linux-docker /bin/bash`
    * Run a container interactively using `$ docker run -t -i kalilinux/kali-linux-docker /bin/bash`
    * Attach to an already running container using `$ docker attach container_id`
* Copy a file to a container using `$ docker cp hostsrcfile container_id:containerdstfile`
* Save the state of a container using `$ docker commit container_id username/imagename`
    * Optionally you can include commit messages with `-m 'message details in quotes'`
* Leave and shutdown running containers (be sure to first save its state)
    * When attached, exit it using `$ exit`
    * Gracefully stop a running container from outside the attached terminal using `$ docker stop [option] container_id`
    * Kill a running container from outside the attached terminal using `$ docker kill [option] container_id`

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