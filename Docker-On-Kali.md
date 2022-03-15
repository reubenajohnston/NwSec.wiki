# Install Docker on Kali
* `# cd /tmp`
* `# printf "%s\n" "deb [arch=amd64] https://download.docker.com/linux/debian buster stable" | tee /etc/apt/sources.list.d/docker-ce.list`
* Add Docker PGP key: `# curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -`
* Configure Docker APT repository `# echo 'deb [arch=amd64] https://download.docker.com/linux/debian buster stable' > /etc/apt/sources.list.d/docker.list`
* Fingerprint checking: `# apt-key fingerprint 0EBFCD88`
* Update APT: `# apt-get update`
* Install Docker: `# apt-get install -y docker-ce docker-ce-cli containerd.io`
* Enable Docker service to start after boot: `# systemctl enable docker --now`
* Enable permissions for your user (requires logout or reboot): `# usermod -aG docker <USERNAME>`
* Test Docker was installed correctly: `$ docker run hello-world`
* If you are having troubles installing via apt, just download the *.deb packages directly (see [here](https://docs.docker.com/engine/install/debian/) and note other OS are also described at similar links)

# Useful websites
* Official [documentation](https://docs.docker.com/engine/reference/commandline/docker)
* https://www.kali.org/docs/containers/installing-docker-on-kali/
* https://www.kali.org/news/official-kali-linux-docker-images
* https://gitlab.com/kalilinux/build-scripts/kali-docker
* https://github.com/jhu-information-security-institute/NwSec/wiki/JHUISI-VM#create-additional-disks