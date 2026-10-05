[Android](Android)

[Asahi](Asahi)

[Backdoor](Backdoor)

[Cheap](Cheap)

[Emulator](Emulator)

[iOS](iOS)

[MacOS9](MacOS9)

[Sideloading](Sideloading)

[SmartWatch](SmartWatch)

[Starlink](Starlink)

[Swift](Swift)

[Rust](Rust)

[Xiaomi](Xiaomi)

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
## Updates to Full Disk Access in macOS

- https://developer.apple.com/news/?id=p6zjojqw
- https://news.ycombinator.com/item?id=49937631

## Apple Intelligence and Siri phones home every 15min with personal data and can not be turned off

- https://dbushell.com/2026/09/22/apple-intelligence/
- https://news.ycombinator.com/item?id=49797982

## M5 Ultra Mac Studio Review

- https://www.macstories.net/stories/m5-ultra-mac-studio-review-the-dream-mac-for-local-ai-agents/
- https://news.ycombinator.com/item?id=49787313

## Turn off Apple Intelligence on macOS 27 and get its disk space back

- https://github.com/omlahore/RemoveMacAI
- https://news.ycombinator.com/item?id=49957116

## macOS 27: Workaround to avoid downloading AI models and save storage

- https://www.reddit.com/r/MacOSBeta/comments/1vlnf13/workaround_to_avoid_downloading_ai_models_and/
- https://news.ycombinator.com/item?id=49787535

## Apple releases iPhone Duo simulator and Xcode 27.1 beta

- https://developer.apple.com/documentation/xcode-release-notes/xcode-27_1-release-notes
- https://news.ycombinator.com/item?id=49758419

## iCloud+ Hide My Email addresses will remain on icloud.com

- https://developer.apple.com/news/?id=1ptvdtcm
- https://news.ycombinator.com/item?id=49426564

## Apple announces changes for apps in the European Union

- https://www.apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/
- https://news.ycombinator.com/item?id=49348055

## Show HN: Yap – OSS on-device voice dictation for macOS with no model to download

- https://github.com/FrigadeHQ/yap
- https://news.ycombinator.com/item?id=49073834

## Reynard: A real Firefox web browser for iOS 13 or later

- https://github.com/minh-ton/reynard-browser
- https://news.ycombinator.com/item?id=48930397

## Apple Silicon Exec Explains Mac Mini AI Demand and On-Device Future

- https://www.macrumors.com/2026/07/06/apple-silicon-exec-explains-mac-mini-ai-demand/
- https://news.ycombinator.com/item?id=48805598

## Apple decided not to roll out Siri in EU after denied request for exemption

- https://www.reuters.com/business/apple-failed-make-its-ai-tool-comply-eu-regulations-eu-commission-says-2026-06-09/
- https://news.ycombinator.com/item?id=48463024

## CVE-2026-28952: Apple macOS 26.5 Kernel Vuln found by Claude

- https://support.apple.com/en-us/127115
- https://news.ycombinator.com/item?id=48273169

## Advanced Mac Substitute

- https://www.v68k.org/advanced-mac-substitute/
- https://forum.lunduke.com/t/advanced-mac-substitute/4100

## Microsoft to Brick Office 2019 for Mac on July 13, 2026

- https://support.microsoft.com/en-us/office/update-microsoft-365-or-office-on-your-macos-or-ios-device-f418ae5d-bb5f-4078-b3d9-9340f5dd084e
- https://news.ycombinator.com/item?id=48140585

## PearOS: macOS Clone, based on Arch Linux KDE Plasma

- https://pearos.xyz
- https://www.youtube.com/watch?v=OkVCG0BrXjw
- https://distrowatch.com/table.php?distribution=pearos
- https://lunduke.locals.com/post/7914448/pearos-pearos-macos-clone-based-on-arch-linux-kde-plasma-https-pearos-xyz-https-di

## Show HN: Run TRELLIS.2 Image-to-3D generation natively on Apple Silicon

- https://github.com/shivampkumar/trellis-mac
- https://news.ycombinator.com/item?id=47828896

## Apple fixes bug that cops used to extract deleted chat messages from iPhones

- https://techcrunch.com/2026/04/22/apple-fixes-bug-that-cops-used-to-extract-deleted-chat-messages-from-iphones/
- https://news.ycombinator.com/item?id=47868867

## Running YOLO26 Natively on Apple Silicon with MLX

- https://www.webai.com/blog/running-yolo26-natively-on-apple-silicon-with-mlx
- https://blog.roboflow.com/yolo26/
- https://news.ycombinator.com/item?id=45670744

## Gemma 4 on iPhone

- https://apps.apple.com/nl/app/google-ai-edge-gallery/id6749645337
- https://news.ycombinator.com/item?id=47652561

## Ruckus: Racket for iOS

- https://ruckus.defn.io
- https://news.ycombinator.com/item?id=47614532

## Apple at 50: My journey to the Mac – anderegg.ca

- https://anderegg.ca/2026/04/01/apple-at-50-my-journey-to-the-mac
- https://news.ycombinator.com/item?id=47653493

## I ported Mac OS X to the Nintendo Wii

- https://bryankeller.github.io/2026/04/08/porting-mac-os-x-nintendo-wii.html
- https://news.ycombinator.com/item?id=47691730

## I Built a Reproducible Mac Setup with Nix

- https://kunchenguid.substack.com/p/how-i-built-a-reproducible-mac-setup
- https://news.ycombinator.com/item?id=47654359

## Apple approves driver that lets Nvidia eGPUs work with Arm Macs

- https://www.theverge.com/tech/907003/apple-approves-driver-that-lets-nvidia-egpus-work-with-arm-macs
- https://news.ycombinator.com/item?id=47640380

## April 2026 TLDR Setup for Ollama and Gemma 4 26B on a Mac mini

- https://gist.github.com/greenstevester/fc49b4e60a4fef9effc79066c1033ae5
- https://news.ycombinator.com/item?id=47624731

## Show HN: Apfel – The free AI already on your Mac

- https://apfel.franzai.com
- https://news.ycombinator.com/item?id=47624645

## Run virtualized iOS with Private Cloud Compute drivers

- https://github.com/wh1te4ever/super-tart-vphone-writeup
- https://news.ycombinator.com/item?id=47582952

## Cherri – programming language that compiles to an Apple Shortcut

- https://github.com/electrikmilk/cherri
- https://news.ycombinator.com/item?id=47549824

## My MacBook keyboard is broken and it's insanely expensive to fix

- https://tobiasberg.net/posts/my-macbook-keyboard-is-broken-and-its-insanely-expensive-to-fix/
- https://news.ycombinator.com/item?id=47566143

## Apple Business

- https://www.apple.com/newsroom/2026/03/introducing-apple-business-a-new-all-in-one-platform-for-businesses-of-all-sizes/
- https://news.ycombinator.com/item?id=47504112

## Hundreds of Millions of iPhones Can Be Hacked With a New Tool Found in the Wild

- https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain
- https://news.ycombinator.com/item?id=47426246

## macOS 26 breaks custom DNS settings including .internal

- https://gist.github.com/adamamyl/81b78eced40feae50eae7c4f3bec1f5a
- https://news.ycombinator.com/item?id=47442690

## The Neo cannot scale with macOS behind on the basics

- https://blog.apotenza.com/the-neo-cannot-scale-with-macos-behind-on-the-basics
- https://news.ycombinator.com/item?id=47413255

## Apple researchers develop on-device AI agent that interacts with apps for you

- https://9to5mac.com/2026/02/20/apple-researchers-develop-on-device-ai-agent-that-interacts-with-apps-for-you/
- https://news.ycombinator.com/item?id=47106866

## 27-year-old Apple iBooks can connect to Wi-Fi and download official updates

- https://old.reddit.com/r/MacOS/comments/1r8900z/macos_which_officially_supports_27_year_old/
- https://news.ycombinator.com/item?id=47066241

## Reading the undocumented MEMS accelerometer on Apple Silicon MacBooks via iokit

- https://github.com/olvvier/apple-silicon-accelerometer
- https://news.ycombinator.com/item?id=47084000

## A deep dive into Apple's .car file format

- https://dbg.re/posts/car-file-format/
- https://news.ycombinator.com/item?id=47014002

## Sub-Millisecond RAG on Apple Silicon. No Server. No API. One File

- https://github.com/christopherkarani/Wax
- https://news.ycombinator.com/item?id=47048731

## Apple's latest attempt to launch the new Siri runs into snags

- https://www.bloomberg.com/news/articles/2026-02-11/apple-s-ios-26-4-siri-update-runs-into-snags-in-internal-testing-ios-26-5-27
- https://news.ycombinator.com/item?id=46980039

## Resizing windows on macOS Tahoe – the saga continues

- https://noheger.at/blog/2026/02/12/resizing-windows-on-macos-tahoe-the-saga-continues/
- https://news.ycombinator.com/item?id=46997008

## Apple Changes How You Order a Mac

- https://www.macrumors.com/2026/01/31/apple-changes-how-you-order-a-mac/
- https://news.ycombinator.com/item?id=46840117

## Apple to soon take up to 30% cut from all Patreon creators in iOS app

- https://www.macrumors.com/2026/01/28/patreon-apple-tax/
- https://news.ycombinator.com/item?id=46801419

## Reliable 25 Gigabit Ethernet via Thunderbolt

- https://kohlschuetter.github.io/blog/posts/2026/01/27/tb25/
- https://news.ycombinator.com/item?id=46786575

## Apple Platform Security (Jan 2026)

- https://help.apple.com/pdf/security/en_US/apple-platform-security-guide.pdf
- https://news.ycombinator.com/item?id=46837814

## Apple's MacBook Pro DFU port documentation is wrong

- https://lapcatsoftware.com/articles/2026/2/1.html
- https://news.ycombinator.com/item?id=46852096

## Apple introduces new AirTag with longer range and improved findability

- https://www.apple.com/newsroom/2026/01/apple-introduces-new-airtag-with-expanded-range-and-improved-findability/
- https://news.ycombinator.com/item?id=46765819

## iPhone 5s Gets New Software Update 13 Years After Launch

- https://www.macrumors.com/2026/01/26/iphone-5s-software-update/
- https://news.ycombinator.com/item?id=46774108

## Can you slim macOS down?

- https://eclecticlight.co/2026/01/21/can-you-slim-macos-down/
- https://news.ycombinator.com/item?id=46702411

## Show HN: Lume 0.2 – Build and Run macOS VMs with unattended setup

- https://cua.ai/docs/lume/guide/getting-started/introduction
- https://news.ycombinator.com/item?id=46670181

## Intricuit: A touchscreen add-on for Mac laptops

- https://intricuit.com
- https://archive.is/nHwlM
- https://news.ycombinator.com/item?id=46536897
- https://archive.is/8b4Y0

## Apple Creator Studio

- https://www.apple.com/newsroom/2026/01/introducing-apple-creator-studio-an-inspiring-collection-of-creative-apps/
- https://news.ycombinator.com/item?id=46601157

## Open-source iCloud Photos Downloader (AKA escape from iCloud)

- https://github.com/icloud-photos-downloader/icloud_photos_downloader
- https://news.ycombinator.com/item?id=46578921
- https://archive.is/H8IEu

## Apple Withdraws iOS 18 Security Updates

- https://www.forbes.com/sites/zakdoffman/2025/12/27/apples-iphone-upgrade-hundreds-of-millions-of-users-must-act-now/
- https://archive.is/DZP4O
- https://news.ycombinator.com/item?id=46577635
- https://archive.is/lE8Kj

## macOS 26.2 update enables 160MHz channels on 5GHz Wi-Fi networks

- https://www.cultofmac.com/news/apple-quietly-boosts-wi-fi-speeds-newer-macs-ipads
- https://archive.is/GE5Ev
- https://news.ycombinator.com/item?id=46518293
- https://archive.is/VI5gB

## GhostBSD Comes Up with Gershwin, a New Desktop Environment with OS X Like Looks (2025)

- https://itsfoss.com/news/ghostbsd-launches-gershwin/
- https://archive.is/K0H5F
- https://news.ycombinator.com/item?id=46483850
- https://archive.is/dtisK

## Gershwin-desktop: OS X-like Desktop Environment based on GNUStep

- https://github.com/gershwin-desktop/gershwin-desktop
- https://news.ycombinator.com/item?id=46484662
- https://archive.is/FWTJz

## Apple will not let me join the Developer Program – and will not say why

- https://blog.kulman.sk/apple-developer-program/
- https://archive.is/6tcMY
- https://news.ycombinator.com/item?id=46131411
- https://archive.is/pxP3O

## Apple will phase out Rosetta 2 in macOS 28

- https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment
- https://archive.is/OgC0k
- https://news.ycombinator.com/item?id=45692116
- https://archive.is/EaMpk

## Apple Shelves Vision Headset Revamp to Prioritize Meta-Like AI Glasses

- https://www.bloomberg.com/news/articles/2025-10-01/apple-shelves-vision-headset-revamp-to-prioritize-meta-like-ai-smart-glasses
- https://archive.is/2CLXe
- https://news.ycombinator.com/item?id=45443885
- https://archive.is/zBzhV

## Detect Electron apps on Mac that hasn't been updated to fix the system wide lag

- https://gist.github.com/tkafka/e3eb63a5ec448e9be6701bfd1f1b1e58
- https://archive.is/Um4lb
- https://news.ycombinator.com/item?id=45437112
- https://archive.is/Dm7tF

## Electron Apps Causing System-Wide Lag on Tahoe

- https://mjtsai.com/blog/2025/09/30/electron-apps-causing-system-wide-lag-on-tahoe/
- https://archive.is/VyeTk
- https://news.ycombinator.com/item?id=45437172
- https://archive.is/ceO4q

## iFixit iPhone Air teardown

- https://www.ifixit.com/News/113171/iphone-air-teardown
- https://archive.is/qeFZL
- https://news.ycombinator.com/item?id=45319690
- https://archive.is/tmE1Q

## Disk Utility still can't check and repair APFS volumes and containers

- https://eclecticlight.co/2021/11/19/disk-utility-still-cant-check-and-repair-apfs-volumes-and-containers/
- https://archive.is/cxA27
- https://news.ycombinator.com/item?id=45322623
- https://archive.is/WidJ0

## AI chat icons at Mac App Store

- https://blog.jim-nielsen.com/2025/mac-app-flea-market/
- https://archive.is/ulP6p
- https://news.ycombinator.com/item?id=45246971
- https://archive.is/oUXoD

## Experimenting with Apple’s AI models inside Shortcuts

- https://sixcolors.com/post/2025/06/experimenting-with-apples-ai-models-inside-shortcuts/
- https://archive.is/XcZ3B

## I launched a Mac utility; now there are 5 clones on the App Store using my story

- https://news.ycombinator.com/item?id=45269827
- https://archive.is/rP7DT

## Apple Explains Why Mac Users in the EU Can't Use iPhone Mirroring

- https://www.thurrott.com/apple/322065/apple-explains-why-mac-users-in-the-eu-cant-use-iphone-mirroring
- https://archive.is/wip/aehSl
- https://news.ycombinator.com/item?id=45274984
- https://archive.is/wip/Pvxr6

## Plugin System at Iina media player

- https://iina.io/plugins/
- https://news.ycombinator.com/item?id=45264190

## Apple Photos App Corrupts Images

- https://tenderlovemaking.com/2025/09/17/apple-photos-app-corrupts-images/
- https://archive.is/oIIKe
- https://news.ycombinator.com/item?id=45274277
- https://archive.is/urzES
- [Archive](Archive)

## iPhone Air

- https://www.apple.com/newsroom/2025/09/introducing-iphone-air-a-powerful-new-iphone-with-a-breakthrough-design/
- https://archive.is/1MQJf
- https://news.ycombinator.com/item?id=45186015
- https://archive.is/yS3ub

## Memory Integrity Enforcement

- https://security.apple.com/blog/memory-integrity-enforcement/
- https://archive.is/LQcuu
- https://news.ycombinator.com/item?id=45186265
- https://archive.is/ExA9s

## Apple Health lies to you about your six months sleep average

- https://github.com/reschandreas/saverage
- https://news.ycombinator.com/item?id=45063704

## Apple Blocks iTorrent App from EU Alternative App Marketplace

- https://www.macrumors.com/2025/08/27/apple-blocks-itorrent-app-eu/
- https://archive.is/SIo7d
- https://news.ycombinator.com/item?id=45043211

## Why Developers Are Struggling on Apple's Increasingly Hostile Platforms

- https://www.magiclasso.co/insights/apple-development/
- https://news.ycombinator.com/item?id=45008322

## 2025-08-12 Apple Notes has a serious problem: text disappearing

- https://www.youtube.com/watch?v=XJ0wVByXFGQ
- [Archive](Archive)

## Fixing too much battery usage of MacBook Pro M1 Max

- https://manuel.bernhardt.io/posts/2025-07-24-macbook-pro-insomnia
- https://news.ycombinator.com/item?id=44745897

## Memory Efficiency in iOS: Reducing footprint and beyond

- https://antongubarenko.substack.com/p/memory-efficiency-in-ios-reducing
- https://news.ycombinator.com/item?id=44636774

## Apple set to stave off daily fines, EU to accept App Store changes, sources say

- https://www.reuters.com/sustainability/boards-policy-regulation/apple-set-stave-off-daily-fines-eu-accept-app-store-changes-sources-say-2025-07-22/
- https://news.ycombinator.com/item?id=44650296

## Mr Browser – Macintosh Repository file downloader that runs directly on 68k Macs

- https://www.macintoshrepository.org/44146-mr-browser
- https://news.ycombinator.com/item?id=44611320

## Apple bans entire dev account, no reason given

- https://twitter.com/rameerez/status/1945784476723810739
- https://news.ycombinator.com/item?id=44601548

## Show HN: Reviving a 20 year old OS X App

- https://andrewshaw.nl/blog/reviving-genius
- https://news.ycombinator.com/item?id=44540724

## Apple's MLX adding CUDA support

- https://github.com/ml-explore/mlx/pull/1983
- https://news.ycombinator.com/item?id=44565668

## Show HN: We made our own inference engine with Rust for Apple Silicon, faster than llama.cpp in all use cases

- https://github.com/trymirai/uzu
- https://news.ycombinator.com/item?id=44570048

## Frame of preference A history of Mac settings, 1984–2004

- https://aresluna.org/frame-of-preference/
- https://news.ycombinator.com/item?id=44505171

## Infinite Mac Construction Set

- https://blog.persistent.info/2025/07/infinite-mac-embedding.html
- https://news.ycombinator.com/item?id=44506012

## Apple vs the Law

- https://formularsumo.co.uk/blog/2025/apple-vs-the-law/
- https://news.ycombinator.com/item?id=44529061

## Upgrading an M4 Pro Mac mini's storage for half the price

- https://www.jeffgeerling.com/blog/2025/upgrading-m4-pro-mac-minis-storage-half-price
- https://news.ycombinator.com/item?id=44532306

## Repaste Your MacBook

- https://christianselig.com/2025/07/repaste-macbook/
- https://news.ycombinator.com/item?id=44531569

## Memory-Level Parallelism: Apple M2 vs. Apple M4

- https://lemire.me/blog/2025/07/09/memory-level-parallelism-apple-m2-vs-apple-m4/
- https://news.ycombinator.com/item?id=44514877

## iPod Linux (2017)

- http://www.ipodlinux.org
- https://news.ycombinator.com/item?id=44505816

## Show HN: Petrichor – a free, open-source, offline music player for macOS

- https://github.com/kushalpandya/Petrichor
- https://news.ycombinator.com/item?id=44515266

## Apple just released a weirdly interesting coding language model

- https://9to5mac.com/2025/07/04/apple-just-released-a-weirdly-interesting-coding-language-model/
- https://news.ycombinator.com/item?id=44472062

## I extracted the safety filters from Apple Intelligence models

- https://github.com/BlueFalconHD/apple_generative_model_safety_decrypted
- https://news.ycombinator.com/item?id=44483485

## Applite – A macOS native GUI for homebrew

- https://aerolite.dev/applite
- https://news.ycombinator.com/item?id=44489894

## Finding a 27-year-old easter egg in the Power Mac G3 ROM

- https://www.downtowndougbrown.com/2025/06/finding-a-27-year-old-easter-egg-in-the-power-mac-g3-rom/
- https://news.ycombinator.com/item?id=44365806

## Snow - Classic Macintosh emulator

- https://snowemu.com
- https://news.ycombinator.com/item?id=44385562

## Fix "pulsing" sensation when charging MacBook

- https://old.reddit.com/r/apple/comments/1lgaw7m/psa_if_when_charging_your_macbook_you_get_a/
- https://news.ycombinator.com/item?id=44333085

## Infinite Mac can now emulate early Mac OS X in the browser

- https://blog.persistent.info/2025/03/infinite-mac-os-x.html
- https://news.ycombinator.com/item?id=43463289

## iOS 26 Will Let You Add Your U.S. Passport to Wallet for Identity Verification

- https://www.macrumors.com/2025/06/10/ios-26-passport-wallet-identity-verification/
- https://news.ycombinator.com/item?id=44297464

## WWDC Interview: Craig & Joz on Why Siri's Not Ready, AI Vision and iPadOS

- https://www.youtube.com/watch?v=Pt3qAWxIbrU
- https://odysee.com/@Coldfusion:f/apple%E2%80%99s-ai-disaster-a-rare-failure:a
- https://lunduke.locals.com/post/7013391/according-to-tech-reviewers-and-former-engineers-apple-has-dropped-the-ball-on-ai-their-demos-used

## umac Macintosh emulator on a Pi Pico Zero with a tiny LCD in a replica Macintosh

- https://github.com/all2coolnick/pico-mac-nano
- https://lunduke.locals.com/post/7020784/im-just-gonna-leave-this-here-https-github-com-all2coolnick-pico-mac-nano
- PicoMacNano looks like Mactini https://www.youtube.com/watch?v=BGGOn-H7s3Q

## iPhone 11 emulation done in QEMU

- https://github.com/ChefKissInc/QEMUAppleSilicon
- https://news.ycombinator.com/item?id=44258670

## macOS Tahoe brings a new disk image format

- https://eclecticlight.co/2025/06/12/macos-tahoe-brings-a-new-disk-image-format/
- https://news.ycombinator.com/item?id=44259132

## My first attempt at iOS app development

- https://mgx.me/my-first-attempt-at-ios-app-development
- https://news.ycombinator.com/item?id=44188214

## Apple introduces a universal design across platforms

- https://www.apple.com/newsroom/2025/06/apple-introduces-a-delightful-and-elegant-new-software-design/
- https://news.ycombinator.com/item?id=44226612
- https://github.com/howinfo/howinfo/wiki/Design#q-does-apple-new-liquid-glass-design-affect-accessibility

## Apple details the end of Intel Mac support and a phaseout for Rosetta 2

- https://arstechnica.com/gadgets/2025/06/apple-details-the-end-of-intel-mac-support-and-a-phaseout-for-rosetta-2/
- https://news.ycombinator.com/item?id=44230509
- https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment
- https://news.ycombinator.com/item?id=44230820

## Apple Containers

- Apple Container Walkthrough/Example
  - https://blog.shadabmohammad.com/apple-brings-a-container-revolution-open-source-docker-alternative-build-in-swift-c2d3ebc076fa
  - https://news.ycombinator.com/item?id=44250557
- Apple announces Foundation Models and Containerization frameworks, etc
  - https://www.apple.com/newsroom/2025/06/apple-supercharges-its-tools-and-technologies-for-developers/
  - https://news.ycombinator.com/item?id=44226978
- Containerization is a Swift package for running Linux containers on macOS
  - https://github.com/apple/containerization
  - https://news.ycombinator.com/item?id=44229348

## Show HN: Smart Silence – Remind your iPhone to stay quiet in quiet places

- https://testflight.apple.com/join/47CJ31VK
- https://news.ycombinator.com/item?id=44116044

## Show HN: I built an AI Agent that uses the iPhone

- https://github.com/rounak/PhoneAgent
- https://news.ycombinator.com/item?id=44155426

## Kelp – simple replacement for homebrew on macOS

- https://news.ycombinator.com/item?id=44030560

## Show HN: Lumier – Run macOS VMs in a Docker

- https://github.com/trycua/cua/tree/main/libs/lumier
- https://news.ycombinator.com/item?id=43985624

## Show HN: KVSplit – Run 2-3x longer contexts on Apple Silicon

- https://github.com/dipampaul17/KVSplit
- https://news.ycombinator.com/item?id=44009321

## Apple to Block Mac Apps from Accessing Your Clipboard

- https://www.macrumors.com/2025/05/12/apple-mac-apps-clipboard-change/
- https://news.ycombinator.com/item?id=43969998

## Apple Wants People to Control Devices with Their Thoughts

- https://www.wsj.com/tech/apple-brain-computer-interface-9ec69919
- https://news.ycombinator.com/item?id=43972032

## New high-quality hash measures 71GB/s on M4

- https://github.com/Nicoshev/rapidhash
- https://news.ycombinator.com/item?id=43981971

## Anylinuxfs – macOS mount any Linux filesystem read/write using NFS and a microVM

- https://github.com/nohajc/anylinuxfs
- https://news.ycombinator.com/item?id=43950954

## Apple's Widget Backdoor

- https://www.youtube.com/watch?v=NdJ_y1c_j_I
- https://news.ycombinator.com/item?id=43955788

## Local AI to generate images

- DiffusionBee: text to images, upscale, etc. Most realistic models are epicrealism and CyberRealistic.

## Local AI to vibe code

Here using model that works at M1 Air https://huggingface.co/mlx-community/

```
xcode-select --install

brew install python cmake coreutils pkg-config pipx sentencepiece mlx

pipx install mlx-lm

ollama run gemma3:latest

mlx_lm.server --model mlx-community/Qwen3-8B-4bit --trust-remote-code --port 8082
```
Install https://localforge.dev

LocalForge Ollama provider settings:
- Choose name: LocalOllama
- Choose ollama from provider types
- No settings required

Qwen provider settings:
- Choose any provider name such as qwen3:latest
- Choose openai as provider type, because we are going to be using openai api v1
- For API key put something like "not-needed"
- For API url put: http://127.0.0.1:8082/v1/ (note the port you used in previous steps)

... To be continued

https://news.ycombinator.com/item?id=43856489

## iOS app that analyzes link behavior like nutrition label, no cloud, open source

- https://news.ycombinator.com/item?id=43983907

## Emulating an iPhone in QEMU

- https://eshard.com/posts/emulating-ios-14-with-qemu
- https://news.ycombinator.com/item?id=43592409

## Technical Analysis – Improper Use of Private iOS APIs in Vietnamese Banking Apps

- https://blog.verichains.io/p/technical-analysis-improper-use-of
- https://news.ycombinator.com/item?id=43502385

## Blasting Past WebP - An analysis of the NSO BLASTPASS iMessage exploit

- https://googleprojectzero.blogspot.com/2025/03/blasting-past-webp.html
- https://news.ycombinator.com/item?id=43493056

## Mac: MARCHintosh 2025

- https://forum.lunduke.com/t/marchintosh-2025-thread/1022
- [Forever](Forever)

## Apple Patches Older iPhones Against 'Sophisticated' Hacker Attacks

- https://www.bitdefender.com/en-us/blog/hotforsecurity/apple-older-iphones-sophisticated-hacker-attacks-ios-18-4
- https://news.ycombinator.com/item?id=43549690

## FSKit: Implement a file system that runs in user space

- https://developer.apple.com/documentation/fskit
- https://news.ycombinator.com/item?id=43540157

## 1997

Here are a couple more articles about the transition of Mac OS to NeXTstep back in 1997. They repeat some facts, but each adds more info.

- https://gitpi.us/article-archive/rhapsody-in-blue/
- https://gitpi.us/article-archive/next-mac-os-to-be-based-on-nextstep/
- https://gitpi.us/article-archive/apple-starts-to-fill-in-the-blanks/

Working on a big one for tonight.

- https://lunduke.locals.com/post/6749793/here-are-a-couple-more-articles-about-the-transition-of-mac-os-to-nextstep-back-in-1997-they-repea

## Use AppleShare 3.9.2 even on Mac OS 7.6

- https://techhub.social/@jimluther/114232494198924466
- https://news.ycombinator.com/item?id=43490413

## Triforce – a beamformer for Apple Silicon laptops

- https://crates.io/crates/triforce-lv2
- https://news.ycombinator.com/item?id=43461701

## Apple M3 Ultra

- Apple M3 Ultra is competitive with Nvidia RTX 5070 Ti, falls short of RTX 5080
  - https://www.notebookcheck.net/Apple-M3-Ultra-crushes-Nvidia-GeForce-RTX-5070-Ti-in-GPU-benchmark-but-falls-short-of-RTX-5080.977089.0.html
  - https://news.ycombinator.com/item?id=43363033
- https://www.apple.com/mac-studio/
- https://www.apple.com/newsroom/2025/03/apple-reveals-m3-ultra-taking-apple-silicon-to-a-new-extreme/
- https://news.ycombinator.com/item?id=43266453
- https://www.apple.com/newsroom/2025/03/apple-unveils-new-mac-studio-the-most-powerful-mac-ever/
- https://news.ycombinator.com/item?id=43266474
- [Pre-order](https://www.apple.com/shop/buy-mac/mac-studio/apple-m3-ultra-with-28-core-cpu-and-60-core-gpu-96gb-memory-1tb).
- Maxed out, without adding additional software:
  - Price: $14k ($14,099.00. Or $1,174.91 per month for 12 months)
  - Apple M3 Ultra chip with 32-core CPU, 80‑core GPU, 32-core Neural Engine
  - 512 GB RAM
  - 16 TB SSD Storage
- https://forum.lunduke.com/t/apple-m3-ultra-is-512-gb-unified-ram-enough-for-ai-use/884

## Apple's Software Quality Crisis

- https://www.eliseomartelli.it/blog/2025-03-02-apple-quality
- https://news.ycombinator.com/item?id=43243075

## Don't Buy into Apple's Hype About AirPods Max Gaining Lossless Audio

- https://www.macrumors.com/2025/03/24/airpods-max-lossless-audio-overhyped/
- https://news.ycombinator.com/item?id=43470039

## Our Changing Relationship with Apple

- https://mjtsai.com/blog/2025/02/27/our-changing-relationship-with-apple/
- https://news.ycombinator.com/item?id=43219182

## Apple Now Selling USB-C to 3.5mm Audio Cable

- https://www.macrumors.com/guide/apple-selling-usb-c-to-3-5mm-audio-cable/
- https://news.ycombinator.com/item?id=43468392

## Does iOS have sideloading yet?

- https://doesioshavesideloadingyet.com
- https://news.ycombinator.com/item?id=43200524

## Accessing region-locked iOS features, such as EU app stores

- https://downrightnifty.me/blog/2025/02/27/eu-features-outside.html
- https://news.ycombinator.com/item?id=43197163

## Security

- Speed or security? Speculative execution in Apple Silicon
  - https://eclecticlight.co/2025/02/25/speed-or-security-speculative-execution-in-apple-silicon/
  - https://news.ycombinator.com/item?id=43169226
  - https://news.ycombinator.com/item?id=42856023
- Kaspersky finds hardware backdoor in 5 generations of Apple Silicon (2024)
  - https://www.xstore.co.za/stuff/2024/01/kaspersky-finds-hardware-backdoor-in-5-generations-of-apple-silicon/
  - https://news.ycombinator.com/item?id=43003230
- New speculative attacks on Apple CPUs
  - https://predictors.fail
  - https://news.ycombinator.com/item?id=42856023
- Multiple new macOS sandbox escape vulnerabilities
  - https://jhftss.github.io/A-New-Era-of-macOS-Sandbox-Escapes/
  - https://news.ycombinator.com/item?id=42084588

## Show HN: FlashSpace – fast, open-source, macOS Spaces replacement

- https://github.com/wojciech-kulik/FlashSpace
- https://news.ycombinator.com/item?id=42984420

## Hotline for modern Apple systems

- https://github.com/mierau/hotline
- https://news.ycombinator.com/item?id=42959841

## Mac(OS)talgia

- https://swallowmygraphicdesign.com/project/macostalgia
- https://news.ycombinator.com/item?id=42990704

## Apple files emergency motion to become defendant in US vs. Google

- https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.1158.0_1.pdf
- https://news.ycombinator.com/item?id=42889297

## Malimite – iOS and macOS Decompiler

- https://github.com/LaurieWired/Malimite
- https://news.ycombinator.com/item?id=42829402

## AirTag

- Turning a Bluetooth device into an Apple AirTag without root privileges
  - https://nroottag.github.io
  - https://news.ycombinator.com/item?id=43196207
- Openhaystack: Build 'AirTags' – track Bluetooth devices via Apple's network
  - https://github.com/seemoo-lab/openhaystack
  - https://news.ycombinator.com/item?id=42835772
- Track your devices via Apple FindMy network in Go/TinyGo
  - https://github.com/hybridgroup/go-haystack
  - https://news.ycombinator.com/item?id=42665367
- Query Apple's FindMy network with Python
  - https://github.com/malmeloo/FindMy.py
  - https://news.ycombinator.com/item?id=42479233
- Apple AirTag 10 year battery
  - https://www.elevationlab.com/blogs/news/introducing-timecapsule
  - https://news.ycombinator.com/item?id=42453207
  - Previous search device has only one year battery: https://www.apple.com/airtag/
  - Aiemmassa etsintälaitteessa on vain yhden vuoden paristo: https://www.apple.com/fi/airtag/

## Apple Photos phones home on iOS 18 and macOS 15

- https://lapcatsoftware.com/articles/2024/12/3.html
- https://news.ycombinator.com/item?id=42533685

## Useful built-in macOS command-line utilities

- https://weiyen.net/articles/useful-macos-cmd-line-utilities
- https://news.ycombinator.com/item?id=42057431

## Apple launches Final Cut Pro 11 with even more AI features

- https://www.theverge.com/2024/11/13/24295486/final-cut-pro-11-apple-announced-ai-new-features
- https://news.ycombinator.com/item?id=42131560

## macOS Sequoia "autocorrects" .sql extension to .sql.s

- https://github.com/zed-industries/zed/issues/16969
- https://news.ycombinator.com/item?id=42136687

## Old videos

- IMG_0416 https://ben-mini.github.io/2024/img-0416
- https://news.ycombinator.com/item?id=42102506

## ChatGPT can now read some of your Mac's desktop apps

- https://techcrunch.com/2024/11/14/chatgpt-can-now-read-some-of-your-macs-desktop-apps/
- https://news.ycombinator.com/item?id=42139419

## Apple M4 Mac Mini with macOS vs. Intel / AMD with Ubuntu Linux Performance

- https://www.phoronix.com/review/apple-m4-intel-amd-linux
- https://news.ycombinator.com/item?id=42128662

## iPod fans evade Apple's DRM to preserve 54 lost clickwheel-era games

- https://arstechnica.com/gaming/2024/11/ipod-fans-evade-apples-drm-to-preserve-54-lost-clickwheel-era-games/
- https://news.ycombinator.com/item?id=42043309

## SmartWatch

- Apple wins $250 US jury verdict in patent case over Masimo smartwatches
  - https://www.reuters.com/legal/masimo-smartwatches-infringe-apple-patents-us-jury-says-2024-10-25/
  - https://news.ycombinator.com/item?id=41955650

## Private Cloud Compute

- Security research on Private Cloud Compute
  - https://security.apple.com/blog/pcc-security-research/
  - https://news.ycombinator.com/item?id=41937664

## Apple Vision

- Run Android ARM64 VR APKs on Apple Vision Pro
  - https://github.com/shinyquagsire23/Klepton
  - https://news.ycombinator.com/item?id=49238818
- Apple Scraps Work on Mac-Connected Augmented Reality Glasses
  - https://archive.is/fbYIh
  - https://news.ycombinator.com/item?id=42901132
- Drawing Graphics on Apple Vision with the Metal Rendering API
  - https://github.com/gnikoloff/drawing-graphics-on-apple-vision-with-metal-rendering-api
  - https://news.ycombinator.com/item?id=41845646
- Traveling with Apple Vision Pro
  - https://azadux.blog/2024/10/08/traveling-with-apple-vision-pro/
  - https://news.ycombinator.com/item?id=41859012
- Apple may stop producing Vision Pro by the end of 2024. Maybe some cheaper devices later.
  - https://www.macrumors.com/2024/10/23/apple-may-stop-producing-vision-pro-by-end-of-2024/
  - https://news.ycombinator.com/item?id=41925006

## Hearing

- Ask HN: How can the elderly tell if the AirPods Pro 2 can correct their hearing?
  - https://news.ycombinator.com/item?id=41863001
- Apple's AirPods Pro hearing health features
  - https://www.theverge.com/24275178/apple-airpods-pro-hearing-aid-test-protection-preview
  - https://news.ycombinator.com/item?id=41909967

## Seeing

- The iPhone feature that lets blind people see with their fingers (2017)
  - https://finance.yahoo.com/news/david-pogue-on-iphone-voiceover-163733668.html
  - https://news.ycombinator.com/item?id=43486436

## JPEG XL in iPhone 16 Pro Yields Incredible Results

- https://fstoppers.com/landscapes/apples-secret-upgrade-iphone-16-pro-yields-incredible-results-682936
- https://news.ycombinator.com/item?id=41902350

## Trump claims Tim Cook called him about EU fining Apple $17B

- https://9to5mac.com/2024/10/17/trump-claims-tim-cook-called-him-about-eu-fining-apple-17-billion/
- https://news.ycombinator.com/item?id=41871153

## Apple lets brands put their stamp on emails and calls to your iPhone

- https://www.theverge.com/2024/10/16/24272053/apple-brands-stamp-emails-calls-iphone
- https://news.ycombinator.com/item?id=41865501

## Apple Intelligence

- Apple software update “bug” enables Apple Intelligence
  - https://lapcatsoftware.com/articles/2025/2/3.html
  - https://news.ycombinator.com/item?id=43008422
- Related about AI: https://github.com/howinfo/howinfo/wiki/AI
- Apple introduces iPad mini built for Apple Intelligence
  - https://www.apple.com/newsroom/2024/10/apple-introduces-powerful-new-ipad-mini-built-for-apple-intelligence/
  - https://news.ycombinator.com/item?id=41849058
- a) AI at On-Device, like at newest Apple Devices and Apple OS.
- b) AI at Off-Device [Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/) to be processed securely. But, only some parts of it is Open Source, and people want to turn off all AI that is Off-Device. [HN discussion](https://news.ycombinator.com/item?id=40639606). Some comments on this [from cryptographer Matt Green](https://threadreaderapp.com/thread/1800291897245835616.html).
- Apple Intelligence summary
  - https://arstechnica.com/ai/2024/10/man-learns-hes-being-dumped-via-dystopian-ai-summary-of-texts/
  - https://news.ycombinator.com/item?id=41806684
- Apple M4 CPU
  - https://news.ycombinator.com/item?id=41501494
  - https://github.com/tzakharko/m4-sme-exploration
- Show HN: I built an open-source Apple Intelligence-like Writing Tool for Windows
  - https://github.com/theJayTea/WritingTools/blob/main/README.md
  - https://news.ycombinator.com/item?id=41864096

## Leaks

- macOS sometimes leaks traffic after system updates
  - https://mullvad.net/en/blog/macos-sometimes-leaks-traffic-after-system-updates
  - https://news.ycombinator.com/item?id=41856883
- iPhone Mirroring at work may expose employees’ personal information
  - https://www.sevcosecurity.com/iphone-mirroring-expose-employee-personal-information/
  - https://news.ycombinator.com/item?id=41776988

## DeskPad – A virtual monitor for screen sharing

- https://github.com/Stengo/DeskPad
- https://news.ycombinator.com/item?id=41800602

## M4 rumours

- https://arstechnica.com/gadgets/2024/10/report-first-wave-of-m4-macs-including-smaller-mac-mini-coming-november-1/
- https://news.ycombinator.com/item?id=41774617

## About Stolen Device Protection for iPhone

- https://support.apple.com/en-us/HT212510
- https://news.ycombinator.com/item?id=39093978

## macOS Sonoma forced installs

- https://www.macintouch.com/post/37381/macos-sonoma-forced-installs/
- https://news.ycombinator.com/item?id=39105069

## FreeForm

1. Vector graphics: Apple FreeForm.
2. Save as PDF.
3. Open PDF with LibreOffice and Edit.
