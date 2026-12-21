# AmneziaWG 3.x alpine abuild source
Contains abuild scripts for amneziawg-kernel-source and amneziawg-tools by [amnezia-vpn](https://github.com/amnezia-vpn/)
## Features
- Automatic rebuild of the `amneziawg.ko` kernel module when the kernel is updated.
## How to add a repository and install amnezia packages for Alpine (x86_64 only)
Add a repository `https://pkgs.oxff.me.in/alpine` to `/etc/apk/repositories`.
Add a repository key to the list of authorized keys:
```bash
wget https://pkgs.oxff.me.in/alpine/rak1-68e24d04.rsa.pub -O /etc/apk/keys/rak1-68e24d04.rsa.pub
```
## Install packages
Install amneziawg-tools and kernel module via apk:
```bash
apk update -U
apk add amneziawg-akms amneziawg-tools
```





