# Install Docker on CENTOS
* See [here](https://docs.docker.com/engine/install/centos/) for more information
* Setup the repository
    ```
    $ sudo yum install -y yum-utils
    $ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
    ```
* Install Docker Engine using `$ sudo yum install docker-ce docker-ce-cli containerd.io docker-compose-plugin`
    * If prompted to accept the GPG key, verify that the fingerprint matches `060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35`, and if so, accept it.
* Enable running Docker commands without sudo
    * `$ sudo groupadd docker`
    * `$ sudo usermod -aG docker <USERNAME>`
    * Logout and the log back in
* Create virtual disk for Docker as outlined [here](Docker)
* Customize storage management for Docker as outlined [here](Docker)
* Enable the Docker daemon using `$ sudo systemctl enable docker`
* Test the installation by running `$ docker run hello-world`
    