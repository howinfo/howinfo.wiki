[Phone](Phone)

## Description

- Website: https://www.fairphone.com
- In English: https://en.wikipedia.org/wiki/Fairphone_4
- Suomeksi: https://fi.wikipedia.org/wiki/Fairphone

## SAMTIME Video Review

- Ubuntu Touch https://www.youtube.com/watch?v=CeuvLg6_f-E
- postmarketOS https://www.youtube.com/watch?v=ZsJqJ7NQSPg

## Status

I'm very happy with Fairphone 4, I have 2 of those, each running different OS. Fairphone 4 is available at local computer shop. There are many different operating system alternatives that already exists and works. Ubuntu Touch has working mobile Internet, has Waydroid for LineageOS apps to run at top of Ubuntu Touch, etc. LineageOS with Android 14, postmarketOS with Gnome/KDE/Phosh etc.

https://github.com/howinfo/howinfo/wiki/Fairphone4

Fairphone 5 most likely works well now with Ubuntu Touch and postmarketOS.

https://github.com/howinfo/howinfo/wiki/Fairphone5

For Brax3Phone, I don't know yet. https://github.com/howinfo/howinfo/wiki/Brax3Phone

Prices depend on where smartphone is bought:
- Fairphone4 with 8 GB RAM and 256GB internal storage cost me over 400 euro, and I also did see same price here recently at local shop
- 2nd Fairphone4 with 128 GB internal storage was presentation model at local phone shop for 149 euro, amazing value
- Somewhere else at web shop, I see Fairphone4 256 GB internal storage model sale for  299 euro

## What devices I recommend

- Tablet: Volla Tablet with Ubuntu Touch https://volla.online/en/volla-tablet/
- Smartphone: Fairphone 4 or Fairphone 5 or, with original green wallet case from Fairphone.
  - With fingers only it is possible to easily change battery, SIM card and microSD card. Other parts with screwdriver.
  - [Fairphone 5](Fairphone5) I don't know does all same work that works at Fairphone 4 https://ounapuu.ee/posts/2024/03/06/fairphone5/
  - [Fairphone 6](Fairphone6) requires screwdriver to open. USB is only USB 2.0, so no external Convergence Lorimi Desktop with [NexDock](NexDock)
- Smartphone, that I have not tried yet: Jolla https://jolla.com
- SmartWatch: PineTime https://pine64.org/devices/pinetime/
  - Battery life: one week (more expensive Android/iOS smartwatch has battery life usually only one day)
    - Ubuntu Touch at SmartPhone, and at Laptop Deskto Ubuntu: Amazfish
    - Waydroid LineageOS Android 13: F-Droid / GadgetBridge
- Convergence: [NexDock](NexDock)
- Jolla:
- Streaming video to external display:
  - Try wireless or USB to external display
  - Or Brave to ChromeCast. Currently researching for alternatives to ChromeCast.
- External storage:
  - SSD drive: T9 Shield 4 TB, that has 2000 Mbps fast file transfer.
  - USB sticks that are fast enough. Maybe with both USB-A and USB-C connectors.

Offtopic, about macOS:

T7 Shield and T9 Shield USB SSD drives can also be used with macOS Mac Silicon, for booting macOS from external drive. At internal drive at M1 Air, I have macOS 26 Beta (minimized) dual boot with Asahi Ubuntu. At external drive T2 Shield 2 TB is macOS 26 Beta, VirtualBox with Ubuntu 25.04 arm64, UTM (Qemu based) with CrystalFetch Win11 downloader from Mac Store.

## What is possible

Ubuntu Touch

- Fairphone4 Convergence
  - USB-C to [NexDock](NexDock) to have fullscreen Ubuntu Touch
    - "Laptop without computer"
    - backlist keyboard
    - touch screen
    - touch pad
    - USB-C ports
    - microSD port
  - EtherCast to external monitor
- Bluetooth:
  - Mouse
  - Keyboard
  - Headset
  - PineTime smartwatch https://pine64.org/devices/pinetime/
    - Battery life: one week (more expensive Android/iOS smartwatch has battery life usually only one day)
      - Ubuntu Touch: Amazfish
      - Waydroid LineageOS Android 13: F-Droid / GadgetBridge
- Waydroid, that is LineageOS Android 13
  - Waydroid Updater: Updates coming often to Waydroid, like Android OS update
  - if installed with Play Store
    - Add to your Google account https://docs.waydro.id/faq/google-play-certification
    - Google Login works best with Brave browser from Play Store, for various Play Store apps that have Google Login
      - Most payment apps work:
        - S-mobiili: Shopping coupons, bank, etc
        - ABC-mobiili: buying gas, carwash, restaurant food, etc
        - Nordea ID
        - Finnair Visa
  - Chat: https://open-store.io/app/deltatouch.lotharketterer/
  - Bank: https://open-store.io/app/monflo.monflo/
  - Productivity apps for Android: Wekan, Trello, ClickUp, Miro
  - F-Droid, from there can be added
    - Aurora Store, that helps with updates
    - Termux, for development, pkg command like apt where is build-essential etc
  - These do not work:
    - OP mobiili: Bank. So instead, use:
      - SMS and key figure list. Not Android/iOS app. (Actually, iOS app is very slow to type numbers at iOS 26 Beta, maybe OP will improve it later)
        - Webbrowser:
        - Morph: Based on Chromium
        - uWolf: Based on Firefox
- LXC/LXD containers, run any Linux at container
- Ubuntu Touch OpenStore:
  - Wekan
  - uWolf: based on Firefox
  - Maps and navigation: uNav, Pure Maps
  - Webber: from URL and Icon make and install web app, similar like [installing PWA app](https://github.com/wekan/wekan/blob/main/docs/Browsers/PWA.md)
- SMS, Phone calls
- Mobile Internet and Hotspot works at Ubuntu Touch
- Camera works at Ubuntu Touch

postmarketOS Gnome Edge, KDE, Phosh, Sway

- Mobile Internet and Hotspot does work newest at postmarketOS
- Camera does not work with default camera app, but may work with some different camera app
- Can be installed with Ubuntu Touch installer
- Fairphone4 USB-C to adapter where USB-A bluetooth keyboard and mouse
- Fairphone4 display from 200x to 100x zoom to show more
- Fairphone4 Chromium Cast to ChromeCast, showing fullscreen of smartphone at TV

## Touch now works at Blender 5 at postmarketOS Fairphone 4

```
sudo su

password: 147147

apk install blender
```

I used bluetooth mouse and bluetooth keyboard for setting up resolution and screen direction from Gnome desktop menus and Blender menus, because Blender menus were too small to click with finger touch. After this, menus are big enough at Blender to use finger touch.

<img src="https://howinfo.github.io/Fairphone4/blender.png" width="100%" height="auto" alt="Blender at postmarketOS Gnome" />

## Install postmarketOS

Easiest is to use web installer: https://flash.postmarketos.org

I currently prefer postmarketOS KDE version.

Dual Boot I did not try yet: https://wiki.postmarketos.org/wiki/Dual_Booting

postmarketOS is full Linux, so it is possible to install LibreOffice, Gimp, Blender etc.
But Blender does not yet support touch, using bluetooth mouse and bluetooth keyboard is required.

After install, press power button shortly to turn on display. Swipe from bottom to top.
postmarketOS has password 147147 .

Updating postmarketOS at Terminal, and installing compiler (alpine-sdk) etc:

´´´
flatpak upgrade
sudo su
# Write password: 147147
apk upgrade
apk add alpine-sdk zip unzip p7zip git nano keepassxc gimp blender tcl tk go
´´´
Removing software:
´´´
apk del blender
´´´

Other links:

- https://postmarketos.org/blog/2024/07/21/pmOS-update-2024-07/
- https://news.ycombinator.com/item?id=41031449

## Install Ubuntu Touch

Ubuntu Touch is mobile OS, it has read-only dualboot OS partition like ChromeOS,
and there is upgrade button at settigs. It is not normal Linux like ´apt-get upgrade´,
OS partition is write-only with limited disk space. But it is possible to use lxc
containers to run any distro CLI. It is also possible to install Snap from OpenStore
and use it to install graphical Linux apps.

Ubuntu Touch OpenStore https://open-store.io where is WeKan https://open-store.io/app/wekan.wekanteam

Installer: https://devices.ubuntu-touch.io/installer/

- I used Ubuntu amd64 .deb package to install.
- From installer Settings menu, I checked: [X] Show hidden System-Image Channels
- From Installation options popup, I selected Channel: ´24.04-2.x/daily´,
  and all checkboxes at that Installation options popup.

1. Buy:

- Fairphone 4 from your local shop, or from Internet
- Flipcase from https://shop.fairphone.com/shop/fairphone-4-flipcase-240

2. Unlock bootloader

- https://support.fairphone.com/hc/en-us/articles/10492476238865-How-to-unlock-and-re-lock-the-bootloader
- https://www.fairphone.com/en/bootloader-unlocking-code-for-fairphone/

3. Install Android 11 for Fairphone 4: https://support.fairphone.com/hc/en-us/articles/18896094650513-How-to-manually-install-Android-on-your-Fairphone

4. Download UBports Installer: https://devices.ubuntu-touch.io/device/fp4/

Ubuntu:
```
sudo snap install ubports-installer
```

Mac:
```
softwareupdate --install-rosetta --agree-to-license
```
Download UBports Installer: https://devices.ubuntu-touch.io/device/fp4/

Mac power cable between Fairphone 4 and Mac to install Ubuntu Touch.

5. At UBports Installer GUI, enable right top Settings / [X] Show hidden System-Image Channels

<img src="https://howinfo.github.io/Fairphone4/ub-hidden-channels.png" width="100%" height="auto" alt="Ubuntu Touch hidden channels" />

6. Install from channel 24.04-1.x/daily, that provides daily new versions of Ubuntu Touch:

<img src="https://howinfo.github.io/Fairphone4/ub-channels.png" width="100%" height="auto" alt="Ubuntu Touch channels" />

## Now is the year of Ubuntu Touch at Mobile

At my Fairphone 4, now works also Mobile Internet. Phone calls have good voice quality, SMS, etc. There are navigation apps, etc. New app is Snapz0r, it can be used to install Ubuntu Snap arm64 packages. I imported my contacts in vCard format. So I'm using Fairphone 4 as my main phone, the only one phone that has SIM card. I'm still setting up remaining software. I also recommended this phone to some other local nerd today.

Here I'm using UT Tweak app to run in multi window mode YouTube, terminal and Morph browser. Connected is bluetooth headset/keyboard/mouse. Currently looking at docs how to at that Ubuntu 20.04 to add new chroot deboostrap for newer Ubuntu 24.04 CLI coding apps to home directory. 

<img src="https://howinfo.github.io/Fairphone4/multiwindow.jpg" width="100%" alt="Ubuntu Touch with multiple windows at Fairphone 4" />

At Ubuntu Touch, from OpenStore installed Waydroid, that uses Android LineageOS. Installed F-Droid, and from that Termux and Aurora Store. From Aurora Store installed WeKan and some other Android apps. With Termux installed blink with `pkg install blink` https://github.com/jart/blink and using it to run WeKan Studio https://github.com/wekan/wekanstudio , with `blink wekan.com`, viewing that webserver pages at Ubuntu Touch Morph browser. One Android bank app did install, but other one did not, because it requires Google Play Services, that I did not try to install.

<img src="https://howinfo.github.io/Fairphone4/waydroid.jpg" width="100%" alt="Ubuntu Touch with Waydroid at Fairphone 4" />

## 3D printed Keyboard

https://github.com/Dakkaron/Fairberry

## Wallet

https://shop.fairphone.com/shop/fairphone-4-flipcase-240

Also other spare parts at this shop.

### OEM unlock

```


1. Android 11 https://support.fairphone.com/hc/en-us/articles/18896094650513-Manually-install-Android-OS-on-your-Fairphone
2. Update newest Android security update.
3. Enable developer settings by clicking about build number many times.
4. Enable USB debugging at developer settings. 
5. Enable OEM unlock at developer settings, from for that
get from Fairphone website unlock code with 1st IMEI and serial

https://support.fairphone.com/hc/en-us/articles/10492476238865-Manage-the-Bootloader
6. adb reboot bootloader
7. fastboot flashing unlock
volume up/down keys to correct selection, power to confirm
8. fastboot flashing unlock_critical
volume up/down keys to correct selection, power to confirm
9. enable USB debugging again
10. adb rebooot fastboot
11. fastboot flash recovery recovery.img
12. mkdir FP4
13. cd FP4
14. Android 11: unzip ../FP4-FP4K-factory.zip
15. ./flash_fp4_factory.sh
16. USB debugging enable
17. Use Ubuntu Installer
```

At Gnome Edge:
1. Hold power button to shutdown
2. Waiting t to boot
3. At black screen, lightly press power button.
4. Swipe from top to bottom.
5. Login with password 147147
6. At settings / display settings, set black screen timer to never.
7. At terminal: `sudo su` , `147147` , `apk update` , `apk search something` , `apk install alpine-sdk` for compiler etc



## Distro

- Ubuntu Touch installer
  - https://devices.ubuntu-touch.io/installer/
  - For me, using M1 Air power USB-C to USB-C cable to Fairphone4, with Mac Ubuntu Touch installer, did work
    - You may check what cable works, to flash recovery. Try many different cables, if one does not work.
    - Download adb for Mac https://developer.android.com/tools/releases/platform-tools
    - Install LineageOS recovery, after that using Ubuntu Touch installer / postmarketOS / Gnome works:
      - Download LineageOS files https://download.lineageos.org/devices/FP4/builds
      - LineageOS wiki page here: https://wiki.lineageos.org/devices/FP4/
      - Installation guide https://wiki.lineageos.org/devices/FP4/install
      - https://wiki.lineageos.org/devices/FP4/install/#installing-lineage-recovery-using-fastboot
      - At Mac: `sudo su`
      - At Fairphone 4, press Volume Down and Power at the same time, to get to fastboot mode
      - At Mac: `./fastboot flash recovery recovery.img`
    - Note: Installing some OS with Ubuntu Touch sometimes works, sometimes not
    - If install fails, in fastboot mode install LineageOS recovery, then it's possible to try installing again with Ubuntu Touch installer
    - Use Ubuntu Touch installer / postmarketOS / Gnome
      - After that, check with Fairphone4 power button clicking lightly once, to turn on display
      - Login with password: `147147`
      - At terminal, type: `sudo su`
      - Type password: `147147`
      - Type some of these:
        - `apk update`
        - `apk upgrade`
        - `apk search blender`
        - `apk install blender`
  - Some apps
    - Bracero, for making CD .iso images
    - Gimp
    - Inkscape
    - Remmina, for VNC and RDP
    - virt-manager, for remote desktop
    - LibreOffice
    - Web browsers, like Chromium, Firefox, Netsurf, Qutebrowser, Morph browser, Konqueror
    - FileZilla
    - Thunderbird, for email
    - KTorrent, for downloading Linux distros
    - HexChat
    -  Terminal for compiling my code
  - Ubuntu Touch
  - postmarketOS
    - Phosh
    - Gnome
    - KDE Plasma Mobile
    - Sway
    - etc
- LineageOS Android 14
  - https://wiki.lineageos.org/devices/FP4/
- Fairphone OS Android 13
  - https://support.fairphone.com/hc/en-us/articles/9979180437393-Fairphone-OS

## postmarketOS Phosh

- There could be some 5G support. Trying to test.
- Password: 147147
- Terminal:
  - Hold volume down. At the same time, press power button 3 times. Later, to get out of terminal, do these again.
    - Username: user
    - Password: 147147
    - `sudo su`
    - Password: 147147
  - Updating:
    - `apk update`
    - `apk upgrade`
  - Graphics and Gaming:
    - `apk install gimp inkscape blender godot krita`
  - Compile tools, where fpc=freepascal that includes fp TUI editor:
    - `apk add alpine-sdk git nano zip unzip p7zip fpc nim zig yabasic nodejs npm mono ruby-full ruby-dev`
    - node alternatives:
      - nodejs: 20
      - nodejs-current: 22
      - nodejs18: 18
      - deno
      - npm
      - pnpm
  - Office with Finland language and spellcheck:
    - `apk add libreoffice libreoffice-lang-fi libreoffice-voikko`
  - Browsers:
    - `apk add chromium chromium-lang firefox firefox-intl mobile-config-firefox firefox-developer-edition konqueror netsurf morph-browser morph-browser-lang`
  - Passwords:
    - `apk add keepassxc keepassxc-lang numberstation

RoR:
```
apk add alpine-sdk ruby-full ruby-dev

gem install rails

gem update --system 3.5.18

gem update
```


## Fosdem 2024 talks

All talks: https://fosdem.org/2024/schedule/

Mobile devices devroom: https://fosdem.org/2024/schedule/track/foss-on-mobile-devices/
