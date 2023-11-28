Welcome to the Network Security wiki (use the sidebar for navigation)!

See the [infrastructure](https://github.com/jhu-information-security-institute/infrastructure) project for general information on VMs, supporting software, etc!

This repository contains multiple Docker images that support activities in the course.
1. [Attack](https://github.com/jhu-information-security-institute/NwSec/tree/master/applications/attack) container used to launch attacks for the exercise and homework activities
1. [DHCP server](https://github.com/jhu-information-security-institute/NwSec/tree/master/applications/dhcpsvr) container that is part of necessary infrastructure
1. [DNS server](https://github.com/jhu-information-security-institute/NwSec/tree/master/applications/dnssvr) container that is part of necessary infrastructure
1. [Intrusion Detection System
](https://github.com/jhu-information-security-institute/NwSec/tree/master/applications/suricata) container that is part of necessary infrastructure
1. [Identity, Policy, Audit server](https://github.com/jhu-information-security-institute/NwSec/tree/master/applications/ipasvr) container with optional infrastructure (i.e., FreeIPA)
1. [Security Information and Event Management](https://github.com/jhu-information-security-institute/NwSec/tree/master/applications/selkssvr) container with optional infrastructure (i.e., SELKS)
1. [WWW server](https://github.com/jhu-information-security-institute/NwSec/tree/master/applications/websvr) container with a Nginx web server that we will attack
1. [Email server](https://github.com/jhu-information-security-institute/NwSec/tree/master/applications/dnssvr) container with Postfix (SMTP) and Dovecot (IMAP/POP3) servers that we will attack
1. TODO (consolidate into one): File share server
1. TODO: Others

The content for the Docker images is segregated within individual folders and sparse checkouts are used along with git to pull and use the images separately.

Please reach out to Reuben Johnston (reub@jhu.edu) for questions.

![matrix-reloaded(small)](https://github.com/jhu-information-security-institute/SVA/assets/11320686/3ef72adb-5901-429c-bcfb-a9c5e23e2cc8)
