# Asahi Linux

## Aurora Silicon: Linux and Windows on M1-M6

- Many Linux distros: Omarchy, Fedora, Ubuntu, Debian
- Upcoming: Windows arm64
- https://aurorasilicon.org
- https://news.ycombinator.com/item?id=51006486
- I tested Ubuntu on M1 Air:
  - External display works with my USB-C Hama adapter
  - Installer GUI resizes disk, and can setup full disk encrypted Ubuntu with password
  - After macOS shutdown, hold power, select Linux, select next etc, after reboot boots to Linux
  - Ubuntu 26.04 can be upgraded to 26.10 with do-release-upgrade the normal way
  - WLAN settings are automatically copied from macOS Ubuntu, so Internet works immediately
  - Font rendering and Firefox YouTube video playback is high quality

## macOS 27 vs. Linux Performance with the Apple M4 on Gravity Linux

- https://www.phoronix.com/review/macos-gravity-linux-m4
- https://news.ycombinator.com/item?id=50939252

## Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release

- https://gravitylinux.org/blog/m4-release/
- https://news.ycombinator.com/item?id=50880229

## Asahi Linux Progress Linux 7.3

- https://asahilinux.org/2026/11/progress-report-7-3/
- https://news.ycombinator.com/item?id=50401867

## Initial Support for the Apple M4 and Apple A18 Pro Make It into Linux 7.4

- https://www.phoronix.com/news/Linux-7.4-SoCs
- https://news.ycombinator.com/item?id=50253512

## Linux at M4 and M5 progress

- https://yuka.dev/blog-2026-10-02-linux-m4.html
- https://news.ycombinator.com/item?id=49933869

## Show HN: Kakehashi – Experimental userspace to run macOS binaries on Linux ARM

- https://github.com/wie-project/kakehashi
- https://news.ycombinator.com/item?id=49145937

## Gravity Linux Alpha Release: Linux on the M4 Mac Mini with GPU and DCP Support

- https://gravitylinux.org/blog/early-alpha-m4-mac-mini/
- https://news.ycombinator.com/item?id=49791468

## Asahi Linux Progress reports

- Asahi Linux on M3 Progress Report
  - https://asahilinux.org/2026/09/m2-episode-1/
  - https://news.ycombinator.com/item?id=49586698
- Asahi Linux Progress Report: Linux 7.2
  - https://asahilinux.org/2026/08/progress-report-7-2/
  - https://news.ycombinator.com/item?id=49456851
- Asahi Linux 7.1 Progress Report
  - https://asahilinux.org/2026/06/progress-report-7-1/
  - Includes fix for macOS 27 Beta
  - https://news.ycombinator.com/item?id=48744518
- Fix for this above: macOS 27 Beta Breaks The Ability To Boot Asahi Linux
  - https://www.phoronix.com/news/macOS-27-Beta-Breaks-Asahi
  - https://news.ycombinator.com/item?id=48462070
- Upgrade to Fedora Asahi Linux Remix 44
  - https://fedoramagazine.org/announcing-fedora-linux-44/
  - GUI upgrade did not work, so using Konsole:
```
# To make upgrade working, I had to remove Gambas
sudo dnf remove gambas3*
sudo dnf upgrade --refresh
sudo dnf install dnf-plugin-system-upgrade
sudo dnf system-upgrade download --releasever=44 --allowerasing
sudo dnf5 offline reboot
sudo dnf5 offline clean
# Installing Gambas again
sudo dnf install gambas3*
```
- https://lunduke.locals.com/post/7890884/asahilinux-fedora-fedora-linux-asahi-remix-44-released-upgrading-in-progress-gui-upgrade
- Progress Report: Linux 7.0
  - https://asahilinux.org/2026/04/progress-report-7-0/
- ALS (Ambient Light Sensor) working on M2 MacBook Air
  — [Calibration extraction & auto-brightness](https://github.com/AsahiLinux/docs/issues/248)
  - https://news.ycombinator.com/item?id=47302621

## M1 Air: Options for External Display

Note: Some Apple Silicon Mac models already work with external display, see https://asahilinux.org/fedora/#device-support

a) Upcoming DisplayPort Alt Mode, can be [compiled](https://asahilinux.org/2026/02/progress-report-6-19/), [Hacker News](https://news.ycombinator.com/item?id=47059275)

b) [DisplayLink EVDI](#displaylink-evdi)

c) [Chromecast](#chromecast), can be laggy

## Distros



#### Apple Silicon

- Internal disk, to get max internal disk space, because Asahi can only be installed to internal disk:
  - Backup all files from internal drive and iCloud
  - Logout from Apple ID
  - Factory Reset: https://support.apple.com/en-us/102664
  - Optionally login without using Apple ID, if you plan to use Linux only.
- External disk for macOS: If your macOS version supports booting from external 1-4 TB SSD that like `Samsung T7 Shield` or `Samsung T9`
  you can try to install macOS to external disk https://support.apple.com/en-us/101578 and
  use it for macOS software, while Asahi Linux can only be installed to internal disk.
  Some macOS versions can boot from external drive, some do not, it has changed many times already, does it work or not.
- Uninstalling distros: https://asahilinux.org/docs/sw/partitioning-cheatsheet/
  - Set Mac to boot to macOS, at macOS Settings
  - If you mess up partitions, Mac does not boot, so you need another Mac to restore macOS in DFU mode: https://support.apple.com/en-us/108900
- Distros:
  - Gravity Linux Alpha Release: Linux on the M4 Mac Mini with GPU and DCP Support
    - https://gravitylinux.org/blog/early-alpha-m4-mac-mini/
    - https://news.ycombinator.com/item?id=49791468
  - Asahi Fedora Remix, official distro: https://asahilinux.org
  - Ubuntu: https://ubuntuasahi.org
  - Debian: https://wiki.debian.org/Teams/Bananas
  - OpenBSD: `curl https://tobhe.de/openbsd/install | sh`
    - https://openbsdonapple.wiki/doku.php?id=apple_silicon:installation
    - https://ftp.openbsd.org/pub/OpenBSD/snapshots/arm64/INSTALL.arm64
  - NetBSD: https://wiki.netbsd.org/ports/evbarm/apple/

#### Intel Mac and Intel/AMD PC

- Linux Mint, recommended: https://linuxmint.com
  1. When booting, hold down Option (⌥) -key or Alt, to select boot from USB
  2. When booted from USB to Linux Mint desktop, connect to Internet via USB cable to Smartphone
  3. After install, connect to Internet via USB cable to Smartphone, and install WLAN driver
     from Driver Manager: https://linuxmint-installation-guide.readthedocs.io/en/latest/drivers.html
- Ubuntu, Kubuntu

#### Chromebook

- https://github.com/xet7/chromebook

#### Multi-CPU Distros

- T2 SDE Linux:
  - https://t2linux.com
  - https://github.com/rxrbln/t2sde
  - T2 SDE at Apple Silicon at some of these videos: https://www.youtube.com/results?search_query=t2+sde+apple+silicon
- BSD:
  - https://www.netbsd.org

#### Confusing Apple Silicon T2-Chip community

- https://t2linux.org
- https://github.com/t2linux
  - According to Google Gemini, T2-Chip community does work with Asahi project
- Distros: https://wiki.t2linux.org/distributions/overview/
  - Confusingly there is distros like Linux Mint that is not for Apple Silicon
  - Unrelated T2 SDE multi-CPU Linux distro did already exist before this Apple Silicon T2-Chip community
  - I don't know is this T2-Chip community info up-to-date. YMMV.

## Progress Report: Linux 6.19

- https://asahilinux.org/2026/02/progress-report-6-19/
- https://news.ycombinator.com/item?id=47059275
- Upcoming DisplayPort Alt Mode

## Fedora Asahi Remix is now working on Apple M3

- https://bsky.app/profile/did:plc:okydh7e54e2nok65kjxdklvd/post/3mdd55paffk2o
- https://news.ycombinator.com/item?id=46769051

## Talk: Asahi Linux - Porting Linux to Apple Silicon

- https://media.ccc.de/v/39c3-asahi-linux-porting-linux-to-apple-silicon
- TLDR: A lot of upstreaming to Linux kernel, just got USB3 upstreamed some days ago. M1/M2 just got external display working to give this presentation, it is not yet at distros, but will be added. M3 now runs Doom, but GPU acceleration and desktop mode does not work at M3 yet.
- https://news.ycombinator.com/item?id=46464426
- https://lunduke.locals.com/post/7567290/asahilinux-talk-asahi-linux-porting-linux-to-apple-silicon-https-media-ccc-de-v-39c3-a

## DisplayLink EVDI

- 2025-10-30 DisplayLink EVDI: External Display for Asahi at M1 and M2
- Driver
  - https://github.com/displaylink-rpm/displaylink-rpm/releases
  - https://github.com/DisplayLink/evdi
  - https://wiki.archlinux.org/title/DisplayLink
  - https://support.displaylink.com/knowledgebase/articles/679060-porting-the-displaylink-ubuntu-driver-to-other-lin
  - https://www.synaptics.com/products/displaylink-graphics/downloads/ubuntu
  - https://support.displaylink.com/knowledgebase/articles/679060
  - https://discussion.fedoraproject.org/t/displaylink-on-fedora-asahi-remix-38/91021/27
  - https://discussion.fedoraproject.org/t/displaylink-on-fedora-asahi-remix-38/91021/41
- DisplayLink Docks, for example:
  - Many adapters:
    - [NÖRDIC](https://noerdic.fi/products/nordic-displaylink-usb-a-ja-usb-c-telakointiasemat-1-15-kolmelle-naytolle-3xhdmi-4k30hz-mac-m1-m2-thunderbolt-3-4-lle?variant=44149086650596&country=FI&currency=EUR&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic) 168 euro
    - [Dacota Platinum D203](https://www.power.fi/tietotekniikka/kaapelit-ja-adapterit/telakat/dacota-platinum-d203-displaylink-telakka/p-1881458/) 249 euro
  - Some adapters:
    - [NÖRDIC](https://noerdic.fi/products/nordic-1-to-11-usb-a-c-docking-station-2xhdmi-1xvga-2xusb3-0-1xrj45-2xsd-msd-card-reader-2xaudio-displayllink-macbook-m1-m2-m3) 90 euro
    - [Belkin](https://www.verkkokauppa.com/fi/product/687019/Belkin-USB-C-Dual-Display-Docking-Station-telakka) 149 euro
  - 2 HDMI:
    - [OWC](https://cdon.fi/tuote/owc-videoadapteri-24-pin-usb-c-han-til-hdmi-usb-c-kun-strom-hun-sort-solv-4k-tuki-74e362ff45f84f90/) 114 euro

More info at https://gemini.google.com

Ubuntu, driver from DisplayLink/Synaptics webpage.
```
sudo apt install evdi-dkms

sudo apt update && sudo apt upgrade

sudo apt install dkms build-essential linux-headers-$(uname -r)

cd ~/Downloads

unzip DisplayLink_USB_Graphics_Software_for_Ubuntu*.zip

chmod +x displaylink-driver*.run

sudo ./displaylink-driver-*.run

sudo systemctl enable displaylink-driver.service

sudo systemctl start displaylink-driver.service

modinfo evdi

sudo reboot
```

## 2025-07-17 Asahi Ubuntu

Currently, after installing Asahi Ubuntu, installing all updates with apt and rebooting,
```
sudo apt update
sudo apt -y dist-upgrade
sudo snap refresh
sudo reboot
```
it shows these errors, and does not continue booting to desktop:
```
power_supply macsmc-ac: driver failed to report 'voltage_now' property: -132
power_supply macsmc-battery: driver failed to report 'charge_behaviour' property: -132
```
I added issue about this to https://github.com/UbuntuAsahi/ubuntu-asahi/issues/177

## 2025-07-17 Asahi Fedora

```
sudo dnf install @development-tools git git-gui p7zip nano wget curl gambas3 godot3
sudo dnf install gimp inkscape numberstation keepassxc fpc* lazarus-ide
sudo dnf install qemu-user qemu-system qemu-ui-gtk qemu-kvm qemu-img ktorrent kimagemapeditor
sudo dnf install blender
# Ladybird
sudo dnf install gn autoconf-archive automake ccache cmake curl git liberation-sans-fonts libglvnd-devel nasm ninja-build patchelf perl-FindBin perl-IPC-Cmd perl-lib qt6-qtbase-devel qt6-qtmultimedia-devel qt6-qttools-devel qt6-qtwayland-devel tar unzip zip zlib-ng-compat-static
./Meta/ladybird.py run
# Gambas
sudo dnf install -y libtool libtool-ltdl-devel gcc make autoconf gawk dumb-devel gmime-devel gmime30-devel libffi-devel mariadb-devel postgresql-devel unixODBC-devel sqlite2-devel libsqlite3x-devel libxslt-devel libv4l-devel glew-devel poppler-devel poppler-glib-devel poppler-cpp-devel qt-devel qt5-qtbase-devel qt5-qtbase-private-devel qt5-qtwebengine-devel qt5-qtx11extras-devel qt5-qtsvg-devel SDL_ttf-devel SDL_mixer-devel SDL-devel SDL2_ttf-devel SDL2_mixer-devel SDL2_image-devel SDL2-devel cairo-devel gtk2-devel gtk3-devel imlib2-devel librsvg2-devel qt-webkit-devel qt5-qtwebkit qt5-qtwebkit-devel openal-soft-devel libjpeg-turbo-devel gtkglext-devel gmp-devel libxml2-devel libXtst-devel gsl-devel pcre-devel dbus-devel libcurl-devel alure-devel gstreamermm-devel libgnome-keyring-devel bzip2-devel libzstd-devel webkit2gtk3-devel ncurses-devel qt6-qtbase-devel qt6-qtwebengine-devel qt6-qtsvg-devel mongo-c-driver-devel
./reconf-all
./configure -C --disable-pdf
make -j$(nproc)
sudo make install
# Etc
sudo dnf install netsurf dillo konqueror ktorrent w3m w3m-img elinks
sudo dnf install vlc yt-dlp ffmpeg npm snapd docker-cli docker-compose dosbox
```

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
