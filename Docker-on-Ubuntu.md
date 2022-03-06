# Install Docker on Ubuntu server x86-64
* `# cd /tmp`
* `# apt-get install ca-certificates curl gnupg lsb-release`
* Add Docker PGP key: `# curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`
* `# echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null`
* Update APT: `# apt-get update`
* Install Docker: `# apt-get install -y docker-ce docker-ce-cli containerd.io`
* Enable Docker service to start after boot: `# systemctl enable docker --now`
* Enable permissions for your user (requires logout or reboot): `# usermod -aG docker <USERNAME>`
* Test Docker was installed correctly: `$ docker run hello-world`
* If you are having troubles installing via apt, just download the *.deb packages directly (see [here](https://docs.docker.com/engine/install/debian/) and note other OS are also described at similar links)

# Docker usage specifics for Ubuntu
* Create a default Ubuntu container
    * Pull a default docker container for Ubuntu using `$ sudo docker pull ubuntu:20.04`

# Useful websites
* https://docs.docker.com/engine/install/ubuntu