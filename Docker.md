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
* See the commit history of a container (similar to VMware snapshots)
    * `$ docker history imagename`
* Revert to a previous commit (similar to reverting to a VMware snapshot)
    * `$ docker tag tagnumber imagename
* Run or attach to running containers
    * Run a container using `$ docker run container_image /bin/bash`
    * Run a container interactively using `$ docker run -t -i container_image /bin/bash`
        * `-d`-containers started in detached mode exit when the root process used to run the container exits
        * `-d=false`-starts container in foreground mode (default)
    * Attach to a container terminal’s standard input, output, and error
        * Options below can be included in the run command above
        * `-a=[]`-Attach to `STDIN`, `STDOUT` and/or `STDERR`
        * `-t`-Allocate a pseudo-tty
        * `-i`-Keep STDIN open even if not attached 
* Leave and shutdown running containers (be sure to first save its state)
    * When attached, exit it using `$ exit`
    * Gracefully stop a running container from outside the attached terminal using `$ docker stop [option] container_id`
    * Kill a running container from outside the attached terminal using `$ docker kill [option] container_id`