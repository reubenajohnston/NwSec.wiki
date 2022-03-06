# Install Docker on Kali
* `# cd /tmp`
* `# printf "%s\n" "deb [arch=$(dpkg --print-architecture)] https://download.docker.com/linux/debian buster stable" | tee /etc/apt/sources.list.d/docker-ce.list`
* Add Docker PGP key: `# $ curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker-ce-archive-keyring.gpg`
* Update APT: `# apt-get update`
* Install Docker: `# apt-get install -y docker-ce docker-ce-cli containerd.io`
* Enable Docker service to start after boot: `# systemctl enable docker --now`
* Enable permissions for your user (requires logout or reboot): `# usermod -aG docker <USERNAME>`
* Test Docker was installed correctly: `$ docker run hello-world`
* If you are having troubles installing via apt, just download the *.deb packages directly (see [here](https://docs.docker.com/engine/install/debian/) and note other OS are also described at similar links)

# Useful websites
* https://www.kali.org/docs/containers/installing-docker-on-kali/
* https://www.kali.org/news/official-kali-linux-docker-images
* https://gitlab.com/kalilinux/build-scripts/kali-docker
