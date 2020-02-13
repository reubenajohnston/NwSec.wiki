# Install Docker on Kali
* `# cd /tmp`
* Add Docker PGP key: `# curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -`
* Configure Docker APT repository `$ echo 'deb [arch=amd64] https://download.docker.com/linux/debian buster stable' > /etc/apt/sources.list.d/docker.list`
* Update APT: `# apt-get update`
* Install Docker: `# apt-get install docker-ce`
* Test Docker was installed correctly: `$ docker run hello-world`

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
* https://www.kali.org/news/official-kali-linux-docker-images
* https://gitlab.com/kalilinux/build-scripts/kali-docker
