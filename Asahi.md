# Asahi Linux

## Progress Asahi Linux 6.15: Some drivers merged to Linux kernel!

- https://asahilinux.org/2025/05/progress-report-6-15/
- https://news.ycombinator.com/item?id=44003436

## Passing the torch on Asahi Linux

- https://asahilinux.org/2025/02/passing-the-torch/

## Hector Martin resigns from Linux kernel and Asahi Linux project lead

TLDR: Asahi Linux project continues without Hector Martin, by other Asahi Linux team members.

- https://marcan.st/2025/02/resigning-as-asahi-linux-project-lead/
- https://news.ycombinator.com/item?id=43036904
- https://lkml.org/lkml/2025/2/7/9
- https://news.ycombinator.com/item?id=42972062

## AAA gaming at Asahi Linux

https://rosenzweig.io/blog/aaa-gaming-on-m1.html

https://news.ycombinator.com/item?id=41799068

## Chromecast

Examples of Chromecast:

1. Chromecast, connected with wireless.
2. Chromecast, having Ethernet adapter for lower latency.
3. Chromecast, that is integrated into TV box, connected via Ethernet for lower latency.

### 2024-02

It is possible to use Chromecast as external monitor as 2nd extended screen:

Chromium / Right Hamburger menu / Cast / Full screen / Next virtual output / Extend to left

This is when using Asahi Fedora KDE at M1 Air. There is 2nd non-active double mouse pointer at other screen.

### 2023-12

Asahi Linux does not support HDMI with M1 Air yet, because HDMI is via Thunderbolt is not yet supported. At M1 Mini HDMI works, because it is via DisplayPort. https://github.com/AsahiLinux/docs/wiki/Feature-Support

But it is possible to use Chromecast. Chromium tab Cast works with some lag. Full screen cast mouse pointer and keyboard input has more lag. Image quality is good. (Maybe another way would be to have remote desktop via wired lan to display, that could maybe be less laggy).

Chromium Snap works at many CPU and distros https://snapcraft.io/docs/installing-snapd ,
here Chromium is used at arm64.
```
sudo dnf install snapd

sudo reboot

sudo snap install chromium
```
At Chromium top right menu ☰ / Cast, you can select to Cast browser or fullscreen. 

Here is M1 Air Asahi Fedora Chromium via WLAN to Chromecast 43" LG LED TV:

<img src="https://howinfo.github.io/asahi/asahi-chromecast.jpg" width="100%" alt="Asahi Chromecast" />

## 2fa GUI: Numberstation

KDE / Discover / Numberstation.

https://git.sr.ht/~martijnbraam/numberstation

## Asahi Linux Arch 2023-06-06 Updating packages
```
sudo pacman -Syuu
```
For many other OS, see package management at https://github.com/howinfo/howinfo/wiki/BSD

## Development software

```
sudo pacman -S git unp zip unzip p7zip qemu-desktop virt-manager remmina libreoffice-fresh \
base-devel gimp inkscape keepassxc lazarus haxe zig godot sqlite3 curl wget mlocate nano
```
base-devel is like build-essential on Debian.

## Nano
```
nano .zshrc
```
To bottom add:
```
export EDITOR=nano

export PATH=~/.meteor:$PATH
```
Close and reopen terminal (like Konsole).

## Node.js

Node.js 14.x version https://wiki.archlinux.org/title/node.js

```
mkdir repos

cd repos

git clone https://github.com/nvm-sh/nvm

cd nvm

./install.sh
``` 
Close and reopen terminal (like Konsole).
``` 
nvm install 14.21.3

nvm use 14.21.3
``` 

## Updating file locations

For package mlocate:
```
sudo updatedb
```
Finding file:
```
locate filename
```
## Installing Meteor.js on arm64

Note: This did not work, got some errors.

Originally from https://github.com/meteor/meteor/pull/12160#issuecomment-1483260406
```
sudo npm -g install @mapbox/node-pre-gyp

sudo npm -g install node-gyp

cd

git clone https://github.com/meteor/meteor .meteor

cd .meteor

git checkout origin/release-2.12

git merge remotes/origin/feature-linux-arm

time ./scripts/generate-dev-bundle.sh

cd ..

nano .bashrc
```
