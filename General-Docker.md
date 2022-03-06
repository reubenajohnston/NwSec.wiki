# Docker general usage overview
* Start and enable docker
    * Start it using `$ systemctl start docker`
    * Enable Docker automatically starting upon reboot using `$ systemctl enable docker`
* View, and delete containers
    * View the containers: `$ docker ps -a`
        * Containers are stored in `/var/lib/docker/containers`
    * Delete a container: `$ docker rm IMAGEID`
* Copy a file to a container using `$ docker cp hostsrcfile container_id:containerdstfile`
* Save the state of a container using `$ docker commit container_id username/imagename`
    * Optionally you can include commit messages with `-m 'message details in quotes'`
* Leave and shutdown running containers (be sure to first save its state)
    * When attached, exit it using `$ exit`
    * Gracefully stop a running container from outside the attached terminal using `$ docker stop [option] container_id`
    * Kill a running container from outside the attached terminal using `$ docker kill [option] container_id`