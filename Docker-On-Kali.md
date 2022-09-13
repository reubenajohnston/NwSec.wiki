# Install Docker on Kali
* Configure Docker APT repository `# printf '%s\n' "deb https://download.docker.com/linux/debian bullseye stable" | sudo tee /etc/apt/sources.list.d/docker-ce.list`
* Add Docker PGP key: `# curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker-ce-archive-keyring.gpg`
* Update APT: `# apt-get update`
* Install Docker: `# apt-get install -y docker-ce docker-ce-cli containerd.io`
* Create virtual disk for Docker as outlined [here](https://github.com/jhu-information-security-institute/NwSec/wiki/Docker)
* Customize storage management for Docker as outlined [here](https://github.com/jhu-information-security-institute/NwSec/wiki/Docker)
* Enable Docker service to start after boot: `# systemctl enable docker --now`
* Enable permissions for your user (requires logout or reboot): `# usermod -aG docker <USERNAME>`
* Test Docker was installed correctly: `$ docker run hello-world`
* Shut the VM down, snapshot your VM, and name it "Docker install"

# Useful websites
* https://www.kali.org/docs/containers/installing-docker-on-kali/
* https://www.kali.org/news/official-kali-linux-docker-images
* https://gitlab.com/kalilinux/build-scripts/kali-docker
