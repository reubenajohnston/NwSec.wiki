# Install Docker on Kali
* `# cd /tmp`
* `# printf "%s\n" "deb [arch=amd64] https://download.docker.com/linux/debian buster stable" | tee /etc/apt/sources.list.d/docker-ce.list`
* Add Docker PGP key: `# curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -`
* Configure Docker APT repository `# echo 'deb [arch=amd64] https://download.docker.com/linux/debian buster stable' > /etc/apt/sources.list.d/docker.list`
* Fingerprint checking: `# apt-key fingerprint 0EBFCD88`
* Update APT: `# apt-get update`
* Install Docker: `# apt-get install -y docker-ce docker-ce-cli containerd.io`
* Enable Docker service to start after boot: `# systemctl enable docker --now`
* Enable permissions for your user (requires logout or reboot): `# usermod -aG docker rjohn177`
* Test Docker was installed correctly: `$ docker run hello-world`
* If you are having troubles installing via apt, just download the *.deb packages directly (see [here](https://docs.docker.com/engine/install/debian/) and note other OS are also described at similar links)

# Managing storage for Docker containers
* Create a new hard disk device and ext4 partition (e.g., /dev/sdb and /dev/sdb1)
    * See [here](https://github.com/jhu-information-security-institute/NwSec/wiki/JHUISI-VM#create-additional-disks)
* Backup current folder: `# mv /var/lib/docker /var/lib/docker-backup && mkdir /var/lib/docker
* Mount the new ext4 partition: `# mount /dev/sdb1 /var/lib/docker`
* Copy contents from original into new folder: `# cp -rf /var/lib/docker-backup/* /var/lib/docker`
* Setup new ext4 partition to automount by editing `/etc/fstab` and adding the line below:

```/dev/sdb1       /var/lib/docker ext4    defaults        0       1```

# Docker usage overview for Kali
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

# Useful websites
* Official [documentation](https://docs.docker.com/engine/reference/commandline/docker)
* https://www.kali.org/docs/containers/installing-docker-on-kali/
* https://www.kali.org/news/official-kali-linux-docker-images
* https://gitlab.com/kalilinux/build-scripts/kali-docker
