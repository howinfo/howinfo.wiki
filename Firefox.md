## Security layers with Firefox etc

1. Firefox Multi-Account Containers Add-On: Javascript in one container can not access cookies of another container.
2. uBlock Origin: Denying access to any known malicious URLs. Filtering ads and other not wanted traffic.
3. Firejail: Firefox can only read/write Downloads directory. With Firefox File/Open, it can not show any files from Documents directory etc.
4. Linux firewall UFW: Disabling network access to ports. Allowing only SSH access from specific IP address with SSH key only, not password. Private ssh key requiring entering password.
5. Hosts file: Denying any access to domains and IP addresses where is known something malicious.
6. Router: WLAN AP isolation (access point isolation), so each computer at WLAN is at it's own private network, it can not access any others in that network.
7. Offline backups at other computer and many separate encrypted harddrives, that are not connected to Internet.
8. Sometimes, emptying harddisk, reinstall distro, full disk encryption, long password.
9. Offline distros, started from USB stick or DVD disk.
10. If some hardware supports Qubes OS, use it for separating software to VMs. Or use Qemu VMs, that after installing are not connected to Internet, during normal usage.

For some Firefox and Firejail related above, configuration details below.

## Mozilla's new Firefox Linux .deb package for Ubuntu and Debian derivatives

https://blog.mozilla.org/en/products/4-reasons-to-try-mozillas-new-firefox-linux-package-for-ubuntu-and-debian-derivatives/

https://news.ycombinator.com/item?id=39105114

## Firefox Nightly for arm64 and amd64

This .deb repo works with Firejail https://firejail.wordpress.com sandbox (so it can only read/write to Downloads directory) at M1 Air at Asahi Ubuntu 23.10 arm64. Snap package did not work with Firejail.

News:
- https://blog.nightly.mozilla.org/2024/04/19/firefox-nightly-now-available-for-linux-on-arm64/

Install page here. More specific details below at this wiki page.
- https://support.mozilla.org/en-US/kb/install-firefox-linux

Hacker News:
- https://news.ycombinator.com/item?id=40092886
- https://news.ycombinator.com/item?id=40098026

## Install Firefox .deb package for Debian-based distributions

To install the .deb package through the APT repository, do the following:

1. Create a directory to store APT repository keys if it doesn't exist:
```
sudo install -d -m 0755 /etc/apt/keyrings
```
2. Import the Mozilla APT repository signing key:
```
wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | sudo tee \
/etc/apt/keyrings/packages.mozilla.org.asc > /dev/null
```
If you do not have wget installed, you can install it with:
```
sudo apt-get -y install wget
```
3. The fingerprint should be `35BAA0B33E9EB396F59CA838C0BA5CE6DC6315A3`. You may check it with the following command:
```
gpg -n -q --import --import-options import-show \
/etc/apt/keyrings/packages.mozilla.org.asc | awk \
'/pub/{getline; gsub(/^ +| +$/,""); \
if($0 == "35BAA0B33E9EB396F59CA838C0BA5CE6DC6315A3") \
print "\nThe key fingerprint matches ("$0").\n"; else print \
"\nVerification failed: the fingerprint ("$0") does not match the expected one.\n"}'
```
4. Next, add the Mozilla APT repository to your sources list:
```
echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] \
https://packages.mozilla.org/apt mozilla main" | sudo tee \
-a /etc/apt/sources.list.d/mozilla.list > /dev/null
```
5. Configure APT to prioritize packages from the Mozilla repository:
```
    echo '
    Package: *
    Pin: origin packages.mozilla.org
    Pin-Priority: 1000
    ' | sudo tee /etc/apt/preferences.d/mozilla
```
6. Update your package list and install the Firefox .deb package:
```
sudo apt-get update && sudo apt-get -y install firefox-nightly firejail firetools
```
7. Optionally, search for language pack and install it, for example Finnish, but at 2024-04-22 I did not get changing language working.
```
sudo apt-cache search firefox-nightly

sudo apt-get -y install firefox-nightly-l10n-fi
```
8. Start Firefox Nightly in Firejail sandbox (so it can only read/write to Downloads directory) by adding bash script
```
nano firefox.sh
```
There add this:
```
firejail /usr/lib/firefox-nightly/firefox
```
Then save and exit nano with: Ctrl-o Enter Ctrl-x

And set it executeable:
```
chmod +x firefox.sh
```
Then move it to Desktop, so you can right click / Run as a program.

Or run at bash with:
```
./firefox.sh
```
That Firefox Nightly path is, because by default .deb package installs Firefox Nightly to that location, and adds symlink:
```
ubuntu@localhost:~$ ls -lah /usr/bin/firefox*
lrwxrwxrwx 1 root root   30 Apr 22 09:48 /usr/bin/firefox-nightly -> ../lib/firefox-nightly/firefox
```
## Configuring Firefox Nightly for Video DownloadHelper

For Linux arm64, it's possible to install Video DownloadHelper from https://www.downloadhelper.net/install-coapp-v2 this way:
```
curl -sSLf https://github.com/aclap-dev/vdhcoapp/releases/latest/download/install.sh | bash
```
Configure Firejail profile. Some part of it I made with Firejail Configuration Wizard, then modified required directories.
- ~/dwhelper is download directory of videos
- ~/.local/share/vdhcoapp is directory of download helper extension
```
mkdir firejail-profiles dwhelper

nano firejail-profiles/firefox-nightly.profile
```
Add there this configuration:
```
# Custom profile for /usr/lib/firefox-nightly/firefox

# file system
include /etc/firejail/disable-common.inc
whitelist ~/.mozilla
whitelist ~/.local/share/vdhcoapp
whitelist ~/dwhelper
whitelist ~/Downloads
include /etc/firejail/whitelist-common.inc
private-tmp
private-dev
blacklist /mnt
blacklist /media

# network

# multimedia
nodvd
notv

# kernel
seccomp
nonewprivs
caps.drop all
noroot
apparmor
```
Edit start script to use this profile:
```
nano ~/Desktop/firefox.sh
```
Change it to have:
```
firejail --profile=~/firejail-profiles/firefox-nightly.profile /usr/lib/firefox-nightly/firefox
```
Then login to some website, click play, verify Video DownloadHelper can download videos.

Also, with Firefox `File/Open File`, check that you can only see content of Downloads directory, not Documents etc.

## Searching for other Firejail profiles

Install search command locate:
```
sudo apt -y install plocate
```
At first install, it updates list of file locations. Later, you can update list of file locations this way:
```
sudo updatedb
```
Then search for Firejail profiles:
```
locate firejail | grep profile | less
```

## Firefox Nightly optional experimental settings

At Firefox Nightly Settings, at 2024-04-22 there are some optional experimental settings:

Changing advanced configuration settings can impact Nightly performance or security.

#### Address Bar: show results during IME composition

An IME (Input Method Editor) is a tool that allows you to enter complex symbols, such as those used in East Asian or Indic written languages, using a standard keyboard. Enabling this experiment will keep the address bar panel open, showing search results and suggestions, while using IME to input text. Note that the IME might display a panel that covers the address bar results, therefore this preference is only suggested for IME not using this type of panel.

#### [X] Cookies: SameSite=None requires secure attribute

Cookies with “SameSite=None” attribute require the secure attribute. This feature requires “Cookies: SameSite=Lax by default”.

#### [X] CSS: Masonry Layout

Enables support for the experimental CSS Masonry Layout feature. See the explainer for a high level description of the feature. To provide feedback, please comment in this GitHub issue or this bug.
Developer Tools: Service Worker debugging
Enables experimental support for Service Workers in the Debugger panel. This feature may slow the Developer Tools down and increase memory consumption.

#### Media: JPEG XL

With this feature enabled, Nightly supports the JPEG XL (JXL) format. This is an enhanced image file format that supports lossless transition from traditional JPEG files. See bug 1539075 for more details.

#### [X] Web API: WebGPU

The WebGPU API provides low-level support for performing computation and graphics rendering using the Graphics Processing Unit (GPU) of the user’s device or computer. The first version of the specification is nearing finalization. See bug 1616739 for more details.

#### WebRTC Global Mute Toggles

Add controls to the WebRTC global sharing indicator that allow users to globally mute their microphone and camera feeds.
