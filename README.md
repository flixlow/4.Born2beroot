*This project has been created as part of the 42 curriculum by flauweri.*

## Description
This project is designed to provide a complete setup and comparison of different operating systems with a focus on security, virtualization, and network management. The goal is to explore system design choices, understand the trade-offs between different Linux distributions, security frameworks, firewalls, and virtualization solutions, and implement a secure and functional environment.

### Project Goal
- Install and configure a Linux operating system (Debian or Rocky Linux)
- Understanding partitioning a disk
- Set up security policies, user and group management
- Install and configure essential services and tools (sudo, openssh, ufw, libpam-pwquality)
- Set up a sudo policies
- Compare OS and security/firewall/virtualization options
- Document findings and choices

## Instructions

To obtain the signature of the .vdi file : `shasum /home/flauweri/sgoinfre/Perso/flauweri/Born2beRoot/Born2beRoot.vdi`

Copy it in a new file into the git repository : `vim signature1.txt`

Compare with : `diff signature.txt signature1.txt`

In Oracle VirtualBox Manager, clone the VM into goinfre.

## Resources
- 42 subject Born2beroot
- guide Born2beroot

## AI usage

- lsblk
- partitioning
- LVM
- ISO file
- attaching ISO to VirtualBox
- Domain name
- /root, /home, /swap
- apt
- sudo
- difference logical volume/physical volume
- /boot
- LUKS
- F, K, f, ext4
- systeme de fichiers, ext4, NTFS,APFS
- GRUB
- tty1
- x86_64
- kernel
- sudo -V
- SSH
- sshd/ssh
- etc/
- client/serveur
- PAM
- echo
- preemption dynamic
- /proc
- grep
- awk
- TCP, UDP, sockets Unix ouvertes
- who / whoami
- uname
- GNU/linux
- lighttpd, apache, nginx
- WorldPress
- PHP
- phpmyadmin
- systemctl
- SSL : Secure Sockets Layer
- curl
- wget
- shasum

## Project Description

- Debian vs Rocky Linux ? Debian recommanded by the subject ofr beginner
- AppArmor vs SELinux ?
- UFW vs firewalld ?
- VirtualBox vs UTM ?
- sudo policies
