Also see: [DOS](DOS)

Also see: [Browsers](Browsers)

## FreeDOS Week Forever

- https://forum.lunduke.com/t/freedos-1-4-rc2-is-out-lets-try-it/194
- https://forum.lunduke.com/t/got-any-cool-dos-tricks/503
- [Forever](Forever)
- [X] FreeDOS 1.4 RC2 Internet with Dillo works at VirtualBox 7.1
- [X] FreeDOS 1.3 Internet with Dillo works at VirtualBox 7.0
- [ ] SSH info
- [ ] Try DOS webserver https://lunduke.substack.com/p/how-to-run-a-dos-based-web-server

## FreeDOS 1.4 RC2

- Download: https://www.ibiblio.org/pub/micro/pc-stuff/freedos/files/distributions/test/
- Previous RC1 news: https://sourceforge.net/p/freedos/news/2025/01/freedos-124-release-candidate-1/

## SPF/PC v4 for MS-DOS, FREEDOS, x86

- https://github.com/moshix/SPFPC
- https://news.ycombinator.com/item?id=47649917

## How to run a DOS-based web server

- https://lunduke.locals.com/post/5022504/how-to-run-a-dos-based-web-server-seriously
- https://news.ycombinator.com/item?id=38705747

## FreeDOS Package Management

https://www.freedos.org

http://freedos.org/download/

Requirements from http://wiki.freedos.org/wiki/index.php/Main_Page

"FreeDOS should run on any standard PC, although for better performance you may want an Intel ‘386 or better processor, 2MB or more memory, and 40MB disk space. "

FreeDOS has some GUI like OzoneGUI and OpenGEM.

When installing to VirtualBox, set harddisk .vdi growable max size to 4000 MB / 4 GB, because LiveCD + BonusCD could take nearly 2 GB total disk space.

1. Install from LiveCD
2. Boot from harddisk
3. Insert BonusCD
4. Edit and save .bat files: `edit update.bat`
6. Update: `update`
7. Search: `search zip`

Packange management TUI:
```
fdimples
```

Package management CLI: https://fdnpkg.sourceforge.net

update.bat
```
fdnpkg update
```
search.bat
```
fdnpkg search %1
```
install.bat
```
fdnpkg install %1
```
reboot.bat
```
reboot
```
shutdown.bat
```
shutdown
```
## FreeDOS browsers

At FreeDOS, Dillo and Arachne.

Also MicroWeb:
- https://lunduke.locals.com/post/5542671/dos-web-browser-microweb-updated
- https://lunduke.locals.com/post/5544552/a-quick-review-of-microweb-2-0-web-browser-for-dos-now-with-gif-image-support-and-ega-vga-too-htt

## DOS 4 related

https://github.com/dos-fx/dos-fx

https://github.com/howinfo/howinfo/wiki/DOS

## FreeDOS Dillo Internet in VirtualBox 7.1

### Install VirtualBox 7.1

FreeDOS Internet works in VirtualBox 7.0 and 7.1, when using Ubuntu 24.10.

Installing:
```
sudo apt install virtualbox-7.1
```
### System
```
Type: Other
Version: DOS
Base Memory: 32 MB
Processors: 1 CPU
Hard disk: 20 GB
Acceleration: Nested paging
```
### Display
```
Video Memory: 20 MB
Graphics Controller: VBoxVGA
```
### Storage
```
IDE Primary Device 0: FreeDOS.vdi (Normal, 20,00 GB)
IDE Primary Device 1: [Optical Drive] FD13LIVE.iso (400,14 MB)
IDE Secondary Device 0: [Optical Drive] FD13BNS.iso (633,70 MB)
```
### Audio
```
Host Driver: Default
Controller: SoundBlaster 16
```
### Network
```
Adaper 1: PCnet-FASTIII (NAT)
```
## Installing Internet
```
fdimples
```
There install:
```
Networking / [X] DILLO

Networking / [X] FDNET
```
Tab to OK

After installing, reboot:
```
reboot
```
Starting Dillo webbrowser
```
cd net

cd dillo

dillo
```
### Shutdown
```
shutdown
```

## The Costa GUI

- https://costa.jacobpalm.dk
- https://forum.lunduke.com/t/costa-a-dos-gui-shell/357

## Related

- https://lunduke.locals.com/upost/6464912/freedos-internet-how-to-get-to-internet-using-dillo-webbrowser-when-running-at-freedos-with-vir?cid=7651161
- https://lunduke.locals.com/post/2739720/dos-doa-no-networking-joy-on-my-bare-metal-freedos-install-on-a-thinkpad-t440p-first-i-trie
- https://lunduke.locals.com/post/2745139/dos-woot-now-i-m-getting-somewhere-i-ll-add-some-info-as-a-comment
- https://lunduke.locals.com/post/2745436/dos-internet-more-pics-arachne-and-telnet
- https://lunduke.locals.com/post/2746490/dos-greg-gauthier-asked-for-my-configuration-details-so-here-it-is-i-put-the-intel-pro10

## The weird Hewlett Packard FreeDOS option (2022)

- https://blog.tmm.cx/2022/05/15/the-very-weird-hewlett-packard-freedos-option/
- https://news.ycombinator.com/item?id=43232057
