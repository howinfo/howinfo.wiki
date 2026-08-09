[AdBlock](AdBlock)

## uAdBlockNG

- uAdBlockNG at Ubuntu Touch OpenStore for global adblocking for all apps

## Ubuntu Touch Week

- Release WeKan App for:
  - [X] Ubuntu Touch 20.04 https://github.com/wekan/wekan-openstore2
  - [X] Ubuntu Touch 16.04 https://github.com/wekan/wekan-openstore
- [X] Installing Ubuntu Touch info at [Fairphone4](Fairphone4) page
- [ ] Translate Ubuntu Touch remaining English to Finnish
- [ ] Install newer Ubuntu Touch

## LXD at Ubuntu Touch

- At 28 minutes of https://www.youtube.com/watch?v=QqNRhQBH2Xo
- LXD works very well at Ubuntu Touch
  - LXD Containers have networking access
  - `sudo lxc list`
  - Fedora, openSUSE, Nix, Noble etc LXD containers running at Ubuntu Touch
  - Even supports system services, like webservers, etc
  - Android drivers at LXD containers
  - LXD supports nesting, like Docker inside of LXD, but it's highly insecure.

## Ubuntu Touch QA 168: Native banking app for Ubuntu Touch for residents of Netherlands

Video: https://www.youtube.com/watch?v=W5X-V370YZ0

This video was streamed about one hour ago. At 9 min 26 sec of this video starts video demo of native professional feel banking app for Ubuntu Touch. Developing that banking app is in progress. It is possible to use banking app for converting euro to crypto money and back, etc. It is currently only for Personal Accounts (not possible to select Business Account) for residents of Netherlands. So they can not yet serve me, resident of Finland, registration process stopped to country selection for me. 2FA step did work with Numberstation 2FA GUI (sudo apt install numberstation), it verified at same step number codes sent to SMS and Email.

App website: https://www.monflo.com

Android app: https://play.google.com/store/apps/details?id=com.koma.monager&hl=en&pli=1

## Fairphone 4

- https://github.com/howinfo/howinfo/wiki/Fairphone4

## Apps at Ubuntu Touch

Date: 2023-05-11

I am using OnePlus 3T smartphone, thas has 6 GB RAM, and that originally had Android 9, sometime I also had LineageOS installed, and then installed Ubuntu Touch back.

Current Ubuntu Touch I am using is based on Ubuntu 16.04. AFAIK there is not that Ubuntu 20.04 based version for OnePlus 3. There is for OnePlus One, and some other models, but 20.04 based version does not yet have as many apps, it's still brand new.

At Ubuntu Touch, using OnePlus 3T works, and are apps for:
- Phone calls
- SMS
- Contacts, importing from vCard or Gmail
- Calendar
- Flashlight
- Camera works
- Gallery
- 4G and WLAN Internet, and Hotspot
- Bluetooth, can be connected to Bluetooth mouse, keyboard, headset
- Terminal, can install some packages with apt (limited space available) or use chroot to home directory (much more space available)
- uAdBlockNG for global adblocking for all apps
- Email with Dekko 2 app
- ProtonMail app, that has also ProtonCalendar and ProtonDrive
- Teleportit, Telegram app
- Discord app
- Warden, native client for Bitwarden (this I recently found, very good)
- 2FA manager, can import export, use Tagger app to read barcodes and QR codes
- 3rdperson, Godot 3D example
- uNav navigation app
- Tux Racer
- UI Tweak Tool, with it can be added root access to use apt, or change windowing mode from fullscreen to separate windows, very useful with multitasking many apps.
- Morph webbrowser, based on Chromium
- More apps at OpenStore

Some of these apps are with features that do not exist or are more limited on Android and iOS, like:
- Terminal for compiling and using apt
- global adblock
- multitasking many apps in different windows
- most apps FOSS with link to repo

So in a way, there are many clear advantages.
