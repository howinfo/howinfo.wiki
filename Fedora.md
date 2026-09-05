[Asahi](Asahi)

# Fedora Week Forever

## a) Asahi Fedora Remix Gnome arm64

[Asahi](Asahi)

## b) Fedora Silverblue amd64 arm64 immutable distro

For using VirtualBox, Fedora Workstation 44 is better than this.

According to this person, you should not recommend Linux Mint to new users anymore, because a lot of software is outdated:

https://www.youtube.com/watch?v=h_zQP73rFO8

Instead, you should recommend Fedora Silverblue:

https://fedoraproject.org/atomic-desktops/silverblue/

I'll try it sometime.

## c) Fedora Workstation Gnome 44 amd64 arm64

#### Ethernet Internet sharing to WLAN

- Works
  - Sharing
    - Fedora Gnome Workstation 44 amd64
      - WPA by default
      - Network controller: Intel Corporation 300/C240 Series Chipset Family CNVi Wi-Fi (rev 10)
  - Connecting
    - iPad
    - iPhone
    - macOS
    - Linux, etc
- Did not work, WEP only
  - Sharing
    - Ubuntu 26.04
      - amd64
      - Asahi arm64
  - Connecting
    - iPad
    - iPhone
    - macOS
    - (only connecting Linux to WEP works)

#### Firewall

Enable and Start Firewall
```
sudo systemctl enable --now firewalld
```
Status of Firewall
```
sudo firewall-cmd --state
```
Open firewall ports for http and https
```
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```
Show what firewall ports are open
```
sudo firewall-cmd --list-services
```
Temporary Start Firewall
```
sudo systemctl start firewalld
```
Temporary Stop Firewall
```
sudo systemctl start firewalld
```
Install Firewall GUI for Gnome
```
sudo dnf install firewall-config
```
Install Firewall GUI for KDE as part of KDE Settings
```
sudo dnf install kcm-firewall
```
Install OpenSnitch Per-App Firewall (similar to macOS Little Snitch)
```
sudo dnf install opensnitch opensnitch-ui
```

#### Hostname

Show Hostname
```
hostnamectl
```
New Hostname
```
sudo hostnamectl set-hostname NEW-NAME --static
```

#### VirtualBox

```
sudo dnf install wget

wget https://download.virtualbox.org/virtualbox/rpm/fedora/virtualbox.repo

sudo mv virtualbox.repo /etc/yum.repos.d/

sudo chown root:root /etc/yum.repos.d/virtualbox.repo

sudo dnf update

sudo dnf install gcc make perl kernel-devel kernel-headers elfutils-libelf-devel VirtualBox-7.2

sudo /sbin/vboxconfig

sudo usermod -aG vboxusers $USER
```
Download VirtualBox Guest Extensions from virtualbox.org and install from VirtualBox extensions menu.
```
sudo reboot
```

# Why Asahi Fedora or Asahi Ubuntu

Apple Silicon is silent.

Linux filesystem is fast.

Flatpak has sandboxing for VSCodium.

# Why not macOS

macOS asks a lot of permissions.

APFS filesystem previously corrupted my local Thunderbird emails.

APFS filesystem is very slow. 

https://www.youtube.com/watch?v=4wVNFaFDIn8

# Why not Win11

NTFS filesystem is slow.

Installing Meteor is slow.

# Why not Omarchy Mac

Snap does not work well enough. I build WeKan Snap packages.

Snap: snapd is installable from the AUR, but it is not recommended for Arch Linux, especially not on Hyperland (there are AppArmor, cgroups, and boot issues).

https://github.com/omarchy-mac/omarchy-mac

# Why not Claude

[Claude](Claude):
- Can fix security issues, but doesn't behave well enough
- Apologizes too often after making a mistake several times, and often confuses two things
- Claude macOS asks for extra permissions to access other programs, asks permission repeatedly
- Claude macOS logged out by itself, and asks to log in again. ChatGPT stays logged in.

[OpenAI Codex ChatGPT](Codex):
- Writes more formally and behaves well
- Seems to work faster than Claude

For maintaining, I use Claude for OSS, ChatGPT for OSS, etc, listed at WeKan sponsors page:

https://wekan.fi/sponsors/
