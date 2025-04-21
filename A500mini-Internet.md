## Disclaimer

I have original paid versions of Amiga 500, Amiga 1200, Amiga Forever, CrossOver, many AmigaOS versions, and a lot of original software. I support other Amiga developers with my money and FOSS code, and I develop FOSS code for Amiga. What I did not previously have, was a way to connect my new A500mini to Internet, and now that is finally possible, with following instructions.

## Connecting A500mini to Internet

Connecting A500mini to Internet using USB to Ethernet adapter has been made possible by C64mini forums, AGS, Team Pandory etc, that made required kernel additions etc. AGS for A500mini is first distro that makes this complex install process easier.

## Compatible USB to Ethernet adapters

According to Team Pandory:

3Com 3C19250, ADS USB-10BT, ATEN USB Ethernet, ASANTE USB To Ethernet Adapter, AOX Endpoints USB Ethernet, Correga K.K., D-Link DSB-650C and DU-E10, Entrega / Portgear E45, I-O DATA USB-ET/T, Jaton USB Ethernet Device Adapter, Kingston Technology USB Ethernet Adapter, Linksys USB10T, Mobility USB-Ethernet Adapter, NetGear EA-101, Peracom Enet and Enet2, Portsmith Express Ethernet Adapter, Shark Pocket Adapter, SMC 2202USB, Sony Vaio port extender, Aten UC210T, ASIX AX88172, Billionton Systems, USB2AR, Billionton Systems, GUSB2AM-1G-B, Buffalo LUA-U2-KTX, Corega FEther USB2-TX, D-Link DUB-E100, Hawking UF200, Linksys USB200M, Netgear FA120, Sitecom LN-029 Sitecom LN-028, Intellinet USB 2.0 Ethernet, ST Lab USB 2.0 Ethernet, TrendNet TU2-ET100, Phy Ethernet Devices, MII Devices, USB Pegasus/Pegasus-II based ethernet device support, Realtek RTL8152 & RTL8153, Most CDC-Ethernet devices

USB to wifi adapters are not compatible currently.

## About Internet connection

I only extracted AGS_Mini_v251.rar to 128 GB USB stick that is formatted FAT32. There was already some other files at USB stick, that I moved to directory "old". In that .rar file was all that is reqired, I did not download any kickstart or any other Pandory files. USB Stick / AGS / Start AGS Pandory is what works with IBrowse, it has Internet connection already. It is not needed to use Miami or any other software.

```
sudo apt-get install unrar

unrar AGS_Mini_v251.rar
```

AGS includes the basic Pandory mini install in the archive, related to connecting to Internet, not full Pandory.

## Installing

1. A500mini firmware 1.2.1 https://retrogames.biz/support/thea500-mini/upgrade/
2. USB stick: SanDisk Ultra USB 3.0, size 128 GB.
3. Connected to A500mini: Original Raspberry Pi USB-C Power Supply, HDMI to my 43" LED TV, USB3 hub to USB gamepad mouse and keyboard, USB Ethernet, USB stick 128 GB.
4. I already had USB to Ethernet adapter, TP-Link UE300, that did work.
AGS recommended Ominive USB-C/USB3.0 to Ethernet adapter, that did work for them.
5. Formatted USB stick to FAT32.
6. Extracted archive to stick (AGS Amiga Game Selector v2.5.1 or newer for A500 mini).
7. Booted A500 mini, select USB Stick / AGS / Start AGS Pandory. Only this option made using Internet possible. At AGS game selection menu, I pressed Esc at USB keyboard to get to Workbench. At Workbench top menu, I select some option to directly boot to Workbench. (At AmigaOS, there is no display flicker or mouse lag at all).
8. Using IBrowse demo version, I downloaded newest IBrowse 3.0 and WARP image datatypes, added my paid license keys for them.
9. To change newest IBrowse 3.0 icon to bottom dock, I found that at Workbench:WBStartup was WBdock, that had icon information that configuration file is s:wbdock.config , there I changed new path SHARED:IBrowse/IBrowse .
10. Downloaded and installed most additional software to SHARED: that is shared directory, limited only by available disk space of USB stick. Other harddrives are fixed limited size. When installing, selected 68040 FPU versions.
11. To download files from other computer at local network, I started temporary PHP devserver with command and computer IP address and directory public, then downloaded with IBrowse: `php -S 192.168.0.20:8000 -t public/` . Other way is to use Amiga SFTP client at AGS.
12. From GitHub, downloaded my most important code repos as .zip files, and did unzip at SHARED:repos

## Related Amiga software

### Code editor, multiple tabs

https://aminet.net/search?query=nowined

### SQLite

https://aminet.net/search?query=sqlite&sort=date&ord=DESC

### FreePascal

https://www.freepascal.org/download.html

### IBrowse webbrowser

Paid, newest:

https://www.ibrowse-dev.net/download.php

### Image datatypes for webbrowsers, image viewers etc

Paid, newest:

https://www.warpdt.co.uk

