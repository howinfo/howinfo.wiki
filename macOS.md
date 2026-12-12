## Update

Homebrew
```
brew upgrade -y
```
MacPorts
```
yes | sudo port selfupdate
yes | sudo port upgrade outdated
```

## macOS Software

Homebrew GUI

```
brew install applite
```
Terminal, where split window to many terminals, like Linux Terminator or Konsole.

But ghostty uses a lot of battery, because it's rendering with GPU, it's better to use original macOS Terminal.
```
brew install ghostty
```
HexChat IRC, install with MacPorts, copy ~/.config/hexchat from Linux to macOS and install:
```
yes | sudo port install xorg-server hexchat certsync
yes | sudo port active openssl
yes | sudo port load dbus
launchctl load -w /Library/LaunchAgents/org.freedesktop.dbus-session.plist
eval $(dbus-launch --sh-syntax)
yes | sudo port unload xorg-server
yes | sudo port load xorg-server
yes | sudo port install certsync
yes | sudo update-ca-certificates
sudo reboot
hexchat
```
Video player
```
brew install iina

brew install vlc
```
Local Password Manager
```
brew install keepassxc
```
## Show HN: Egron, an open-source macOS firewall in the spirit of Little Snitch

- https://github.com/Azzurriii/egron
- https://news.ycombinator.com/item?id=50865651

## Windows Subsystem for macOS

- https://github.com/mxhm11cr/WSM
- https://news.ycombinator.com/item?id=50778583

## Show HN: Rootbar – A bar above the macOS Dock that sorts windows by project

- https://rootbar.app
- https://news.ycombinator.com/item?id=50784033

## 68k Macintosh Ports: Classic Macintosh software, rebuilt for modern macOS

- https://roytinker.com/68k-ports/
- https://news.ycombinator.com/item?id=50111406

## Show HN: Pulse Local, a Mac budgeting app whose AI models run on your machine

- https://pulseos.finance
- https://news.ycombinator.com/item?id=50080275

## Updates to Full Disk Access in macOS

- https://developer.apple.com/news/?id=p6zjojqw
- https://news.ycombinator.com/item?id=49937631

## macOS 15.8.2 Breaks OpenGL

- https://developer.apple.com/forums/verify-human/verify.html?next=/forums/thread/850550
- https://news.ycombinator.com/item?id=50141909

## Turn off Apple Intelligence on macOS 27 and get its disk space back

- https://github.com/omlahore/RemoveMacAI
- https://news.ycombinator.com/item?id=49957116

## macOS 27: Workaround to avoid downloading AI models and save storage

- https://www.reddit.com/r/MacOSBeta/comments/1vlnf13/workaround_to_avoid_downloading_ai_models_and/
- https://news.ycombinator.com/item?id=49787535

## iCloud+ Hide My Email addresses will remain on icloud.com

- https://developer.apple.com/news/?id=1ptvdtcm
- https://news.ycombinator.com/item?id=49426564

## Apple announces changes for apps in the European Union

- https://www.apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/
- https://news.ycombinator.com/item?id=49348055

## Show HN: Yap – OSS on-device voice dictation for macOS with no model to download

- https://github.com/FrigadeHQ/yap
- https://news.ycombinator.com/item?id=49073834

## CVE-2026-28952: Apple macOS 26.5 Kernel Vuln found by Claude

- https://support.apple.com/en-us/127115
- https://news.ycombinator.com/item?id=48273169
