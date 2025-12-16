*This project has been created as part of the 42 curriculum by flauweri.*

# Born2beroot — Project README

## Description
This project provides a complete setup and comparison of different operating systems, focusing on security, virtualization, and network management. The goal is to explore system design choices, understand trade-offs between distributions, security frameworks, firewalls, and virtualization solutions, and implement a secure, functional environment.

### Project goals
- Install and configure a Linux system (Debian or Rocky Linux)
- Understand disk partitioning and Logical Volume Management (LVM)
- Configure users, groups, sudo and password policies
- Install and configure essential services and tools (sudo, OpenSSH, UFW, libpam-pwquality)
- Compare OS choices and security/firewall/virtualization options

## Instructions
1. Compute the SHA-1 signature of the .vdi file:
   `sha1sum /home/flauweri/sgoinfre/Perso/flauweri/Born2beRoot/Born2beRoot.vdi`
2. Save the output to a file in the repository:
   `vim signature1.txt`
3. Compare with the provided signature:
   `diff signature.txt signature1.txt`
4. In Oracle VirtualBox Manager, clone the VM into goinfre and start it.

## Resources
- 42 subject: Born2beroot
- Born2beroot guide

### AI usage
- VirtualBox, UTM, hypervisors
- CPU cores, lsblk, partitioning, LVM, lvresize
- ISO files and attaching them to VirtualBox
- Filesystems: ext4, NTFS, APFS
- GRUB, kernel, boot process, /boot, /root, /home, swap
- LUKS disk encryption
- SSH and sshd
- PAM and libpam-pwquality
- firewalld vs UFW
- Systemd (systemctl), services, SSL, curl, wget, shasum
- Networking: TCP/UDP, open sockets, ports

## Project description

### Notes: Debian vs Rocky Linux
- Debian: community-driven, long history (since 1993), stability, conservative updates, basis for many distros (Ubuntu).
- Rocky Linux: created in 2021 as a downstream RHEL-compatible distribution, long-term stability for enterprise use.

### Notes: AppArmor vs SELinux (MAC)
- SELinux: deny-by-default, uses security labels on files/processes.
- AppArmor: allow-by-default, uses path-based profiles to restrict applications.

### Notes: UFW vs firewalld
- UFW: simple, rule-based, good for beginners and small servers.
- firewalld: dynamic zones and runtime configuration, more flexible for complex setups.

### Notes: VirtualBox vs UTM
- VirtualBox: cross-platform, widely used, good docs and community support.
- UTM: aimed at macOS (Apple Silicon), uses Apple virtualization frameworks.