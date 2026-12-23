[AmigaHyperion](AmigaHyperion)

[AmigaSSH](AmigaSSH)

[Version](Version)

## Amiga Week Forever

- https://forum.lunduke.com/t/amigaweek-forever-in-progress/156/1
- [Forever](Forever)
- [X] Use Amiga Game Selector as base OS
- [X] AmigaShell info
- [X] SSH, SCP, file transfer
- [X] NTP Time Sync info
- [X] MorphOS, how to run at Qemu
- [X] Rexx code info
- [ ] Programming languages
  - [ ] Version control:
     - [X] Omi: New Version Control
       - https://github.com/wekan/omi
       - I was thinking about porting Fossil SCM to Amiga, FreeDOS etc, but instead I created simpler version control with some scripts. CLI uses commands like SQLite and CURL, so for “omi push” it would upload text and files to server, using HTTP(S) FORM, POST, upload field etc. There is username, password, 2FA and language at users.txt for login. Server is like GitHub, so it has API for uploading/downloading changes, and web UI.
       - https://lunduke.locals.com/post/7681638/versioncontrol-amiga-freedos-omi-new-version-control-i-was-thinking-about-porting-fossil
     - [ ] Try is it possible to get Git working. See [Version](Version)
     - [ ] [Fossil](Fossil) Week
       - [ ] Convert all code repos to Fossil SCM SQLite files, and use with Amiga SQLite
       - [ ] Modify Fossil SCM SQLite database to work at Amiga
- Create script, that downloads all development software
- Going towards [Future](Future)

## PaulaNET: Amiga Wifi Internet Access via the Floppy Drive Port

- https://github.com/RobSmithDev/PaulaNET

## The A1200 Is Finally Here… Was It Worth the Wait?

- https://www.youtube.com/watch?v=pAAitZWtN_c

## Hafenbaron – an economic simulation in the style of 'Ports of Call'

- https://amiga-news.de/en/news/AN-2026-12-00023-EN.html
- https://news.ycombinator.com/item?id=50765576

## EmuStudio 0.50 – write and debug code on vintage computers

- https://www.emustudio.net
- https://news.ycombinator.com/item?id=50773113

## LLM on an Amiga 1200

- https://blog.alb42.de/2026/12/03/llm-on-an-amiga-1200/
- https://news.ycombinator.com/item?id=50765842

## From 8-bit Amiga to Synthwave: Original tracks composed on an Amiga in the 90s

- https://vosmeer.com
- https://news.ycombinator.com/item?id=50567385

## IBrowse 3.1 + AmiSSL 6.1 released 2026-11-14

From IBrowse mailing list:

Oliver Roberts / @Futaura / www.futaura.co.uk

We are pleased to announce the immediate availability of IBrowse 3.1.
For less complications, we strongly advise downloading and installing
AmiSSL 6.1 before attempting to install IBrowse 3.1, because secure
connections will not function in IBrowse 3.1 with previous versions of AmiSSL.

See http://www.ibrowse-dev.net/whatsnew/ for more details on the following
changes, and http://www.ibrowse-dev.net/historylog/ for all the changes:

- Built-in WebP Image Decoder added
- OpenSSL 4.x / AmiSSL v6 support
- Decompression and Image Decoding libraries upgraded
- Speed enhancements
- Numerous stability improvements and bug fixes

Both are available to download via http://www.ibrowse-dev.net/download.php
and the installers will take care of everything without losing your settings.

We hope you enjoy the long overdue update, and as always, keep an eye out
for AmiSSL updates to keep your system secure and up to date - these will
always be available from our download page, Aminet or AmiUpdate.

IBrowse 3.1 is a free upgrade for all registered IBrowse 3.0 users, and those
who registered IBrowse 2.5 at the full 68K/PPC rate, both new users and upgrades
(your existing key file can be used with IBrowse 3.1). Users of the 68K only
version of IBrowse 2.5 and older IBrowse versions will need to upgrade
to unlock full functionality.

## AROS on Raspberry Pi

- https://www.youtube.com/watch?v=8dZwGkUKAmA

## Alien 3 Is Getting a Second Chance on the Amiga CD32, More Than 30 Years Later

- https://handheldhideout.neocities.org/articles/alien-3-cd32-second-chance-amiga
- https://news.ycombinator.com/item?id=50281015

## Saku 2026: Mike Battilana from Amiga gives presentation in Finland – Amiga Update

- Video released 15 hours ago at 2026-09-20.
- https://www.youtube.com/watch?v=8jUCni7hRXY

## Saku 2026: Amiga UNIX – The Other Amiga presentation (and world premiere of 68040/68060 patch)

- https://www.youtube.com/watch?v=7xiYYj9FCes

## Amiga Unix, Again

- https://amigaux.org
- https://news.ycombinator.com/item?id=49781436

## Porting my 1993 Amiga game to Godot, with an LLM reading the 68000 assembly

- https://babyloniantwins.com/blog/porting-a-1993-amiga-game-to-godot/
- https://news.ycombinator.com/item?id=49550375

## Code for Amiga with C#

Requirements: Windows, Linux or macOS.

Next, you need to install the .NET 10 SDK. After that, CopperSharp
templates:
```
dotnet new install CopperSharp.Templates@0.1.0-preview.1
```
Then a new project:
```
dotnet new amiga -n HelloAmiga
```
(The command creates a sample project HelloAmiga that is ready to be tested.)

Then it can be compiled to 68k code:
```
cd HelloAmiga

dotnet publish -c Release -r amiga-m68k
```
The result is a 68k native binary that can be transferred to an emulator
or to a real Amiga.

So regular .NET applications cannot be run as is on the Amiga,
but they must be compiled to native code. C# itself is quite
comprehensively supported, for example OO, GC, exceptions and finalizers
work, but most of the System.* namespace is not supported.

But it produces better code than most Amiga C or C++
compilers.

## Dreamfish / H0ffman - From Amiga Musician to Coder, DJ & Game Developer | Demoscene Interview

- https://www.youtube.com/watch?v=mGasvvAAFTY

## Commodore TAC-2 Joystick is back

- TAC = Totally Accurate Controller
- https://commodore.net/store/tac-2/
- https://www.youtube.com/watch?v=fnn4I5AcAqU

## New 2026 Amiga Logo Revealed - Full Amiga Kickstart Update

- https://www.youtube.com/watch?v=i97KHKkhdpc

## Amiga Bill: THE FUTURE OF AMIGA: Mike Battilana on Commodore, Hyperion, AmigaOS, Retro Games Ltd & What's NEXT!

- https://www.youtube.com/watch?v=lp-NAajrc5Q

## Clamiga: Common Lisp for the Amiga

- https://aminet.net/package/dev/basic/clamiga
- https://nnamgreb.de/blog/Clamiga+-+Common+Lisp+for+the+Amiga
- https://news.ycombinator.com/item?id=49281352

## COMMODORE & AMIGA: Has Everything Just Changed?

- In a landmark move, Hyperion Entertainment, Commodore International and Amiga Corporation seem to be in sync - Could this be exciting times ahead?
- https://www.youtube.com/watch?v=pV-o3OwzB-g

## Amiga 500 Core Version 1 is officially here for the MEGA65!

- https://www.youtube.com/watch?v=Y_YNyg2NRtE

## Why 2026 Could Be the Biggest Year for the Amiga in Decades

- https://www.youtube.com/watch?v=gcBXXBhI_aA

## THEA1200 July 2026 Q&A 

- https://www.youtube.com/watch?v=atZFmK9aOCI

## LGR Vlogs: VCF Southwest 2026

- https://www.youtube.com/watch?v=ZzPFjAJGpIA

## Amelinium Web Browser for Amiga

- https://juen.in
- https://eab.abime.net/showthread.php?t=122494
- https://www.youtube.com/watch?v=8XqTsS-3-RE

## Playing Atari ST Music on the Amiga with Zero CPU

- https://arnaud-carre.github.io/2026-05-15-ym-fast-emu/
- https://news.ycombinator.com/item?id=48166920

## AmiBerry now has JIT for macOS

- Now has JIT (Just In Time) that makes AmiBerry faster at macOS
- JIT: https://en.wikipedia.org/wiki/Just-in-time_compilation
- Optimized Amiga Emulator for Linux, macOS, Windows, Android, FreeBSD and Haiku
- https://www.youtube.com/watch?v=wkCXFss9VDs
- https://amiberry.com

## AI for Amiga

- Claude
  - https://github.com/murinsel/AmigaAI
  - https://theoasisbbs.com/amigaai-for-amigaos-brings-claude-to-classic-amiga-systems/
- ChatGPT
  - https://github.com/sacredbanana/AmigaGPT
- Text to Image
  - https://blog.alb42.de/2025/08/29/amidream-0-3/
  - https://blog.alb42.de/programs/#amidream

## Using FS-UAE to run AGS at Linux

<img src="https://howinfo.github.io/amiga/ags-fsuae.png" width="100%" height="auto" alt="AGS running at FS-UAE" />

- https://www.amigagameselector.co.uk
- AGS_UAE_v30

start-amiga.sh:
```
sudo apt-get install -y fs-uae linux-tools-common linux-tools-$(uname -r)
sudo cpupower frequency-set -g performance
mkdir -p /home/username/SHARED/SaveGames
fs-uae amiga.conf
sudo cpupower frequency-set -g powersave
```
amiga.conf:
```
amiga_model = A1200
kickstart_file = /home/username/AGS_UAE_v30/WinUAE/ROMs/AmigaForever/amiga-os-310-a1200.rom 
fast_memory = 8
cpu = 68040
fpu = 68040
z3_mapping = 32bit
jit_compiler = 0
bsdsocket_library = 1
window_width = 1280
window_height = 960
keep_aspect = 1
uaegfx_card = 1
rtg_memory = 16
zorro_iii_memory = 64
expansion_rom_0 = /home/username/AGS_UAE_v30/WinUAE/ROMs/Expansion/picasso_iv_flash.rom
floppy_drive_0_volume = 0
floppy_drive_1_volume = 0
floppy_drive_2_volume = 0
floppy_drive_3_volume = 0
floppy_drive_0_sounds = 0
#sound_output = none/sdl1/alsa/osa
sound_output = alsa
sound_frequency = 44100
sound_volume = 100
low_latency_audio = 1
hard_drive_0 = /home/username/AGS_UAE_v30/WinUAE/AGS_UAE/AGS_Drive.hdf
hard_drive_1 = /home/username/AGS_UAE_v30/WinUAE/AGS_UAE/Workbench.hdf
hard_drive_2 = /home/username/AGS_UAE_v30/WinUAE/AGS_UAE/Work.hdf
hard_drive_3 = /home/username/AGS_UAE_v30/WinUAE/AGS_UAE/Media.hdf
hard_drive_4 = /home/username/AGS_UAE_v30/WinUAE/AGS_UAE/Music.hdf
hard_drive_5 = /home/username/AGS_UAE_v30/WinUAE/AGS_UAE/Emulators.hdf
hard_drive_6 = /home/username/AGS_UAE_v30/WinUAE/AGS_UAE/Premium.hdf
hard_drive_7 = /home/username/AGS_UAE_v30/WinUAE/AGS_UAE/WHD_Demos.hdf
hard_drive_8 = /home/username/AGS_UAE_v30/WinUAE/AGS_UAE/WHD_Games.hdf
hard_drive_9 = /home/username/SHARED
hard_drive_9_label = SHARED
```
Set as executeable:
```
chmod +x start-amiga.sh
```
Run:
```
./start-amiga.sh
```

## Ace is a complete BASIC compiler for the Amiga computer platform

- https://github.com/mdbergmann/ACEBasic
- https://news.ycombinator.com/item?id=47104155

## Interview of Creator of Monkey Island

- https://www.youtube.com/watch?v=2l_Hv7KHe2I

## Create bootable ISO image files which are compatible with the Amiga CD32

- https://github.com/fuseoppl/isocd-win
- https://news.ycombinator.com/item?id=47054857

## YouTube at Amiga

- https://amigabench.itch.io/boingtube
- https://www.youtube.com/watch?v=AJ0dgvczZ7w

## Amiga Desktops Worth Seeing

- https://datagubbe.se/wbshots/
- https://archive.is/YrOGH
- https://news.ycombinator.com/item?id=46557421
- https://archive.is/uk7ad

## Amiga Pointer Archive

- https://heckmeck.de/pointers/
- https://archive.is/3f1S8
- https://news.ycombinator.com/item?id=46554897
- https://archive.is/WHkKC

## Musashi: Motorola 680x0 emulator written in C

- https://github.com/kstenerud/Musashi
- https://news.ycombinator.com/item?id=46535540
- https://archive.is/TmWDc

## Vamos: Run AmigaOS m68k CLI binaries directly on your Mac or PC

- https://github.com/cnvogelg/amitools/blob/main/docs/vamos.md
- https://archive.is/C2CsE
- https://news.ycombinator.com/item?id=46535515
- https://archive.is/Klfxv

## Native Amiga Filesystems on macOS / Linux / Windows with FUSE

- https://github.com/reinauer/amifuse
- https://news.ycombinator.com/item?id=46473726

## Recommended: ArosOne (or Icaros) at VirtualBox x86/amd64:

- A lot of development stuff included
- Newest VirtualBox. I used Debian 13 amd64: `sudo modprobe -r kvm_intel && sudo modprobe -r kvm`
- ArosOne at VirtualBox:
  - Operating System: Other/Unknown (Newest ArosOne 32bit iso install)
  - 20 GB disk
  - Network adapter: Intel PRO/1000 MT Desktop (NAT)
  - Video Memory: 33 MB
  - RAM: 4096 MB
  - Resolution at Grub menu: 1024x786, with VirtualBox 
  - Workbench / AROS / Prefs / Network Preferences:
    - Name: net0, Device: e1000.device
- ArosOne at [Qemu](Qemu#AROS)

## Native AROS x86

At any Amiga, native is always better experience than emulated.

You can natively run AROS i386 or AROS amd64 using officially supported hardware like
ASUS P8Z68-V LX (or Gigabyte GA-MA770T UD3/UD3P)
like mentioned at https://arosnews.github.io/aros-x86-summary-2024/
using AROS distro that contains a lot of software like AROS One or Icaros:
https://aros.sourceforge.io/download.html

## Apollo A6000 that has working keyboard and redesigned Vampire FPGA 68080 board with many improvements

- https://a6000.net
- Live Demo and Q&A With The Apollo Team https://www.youtube.com/watch?v=mMiGrvHQpho
- https://lunduke.locals.com/post/7334101/amiga-a6000-vampire-fpga-68080-amiga-a6000-live-demo-and-q-a-with-the-apollo-team-https

## MorphOS at PPC Mac Mini G4 Radeon

This Mac has best silent experience with MorphOS. Because other Macs are too noisy,
like PowerBook G4 and G5 tower. There is modern web browser [Wayfarer](https://wayfarer.icu), etc.

## Upcoming Amiga Mirari: AmigaOS 4.x/MorphOS/PPCLinux

- Development progress of new Amiga computer
- https://mirari.vitasys.nl
- https://www.youtube.com/watch?v=0xOxPA4QPlI

## New Amiga Web Browser for A600GS and A1200NG

- AmiBrowser is an HTML 5 capable web browser built for 68K A600GS and A1200NG with Zune/MUI.
- It uses Chromium ARM libraries to power the native rendering of the web pages.
- https://www.a600gs.com/news/News_Release_AmiBrowser.pdf
- https://www.a600gs.com
- https://www.a1200.com
- https://www.youtube.com/watch?v=sCori6RvTAE
- [A600GS vs A1200NG](A600GS-vs-A1200NG)

## Amiga 600 PiStorm - A600 Portable Setup Series

- https://www.youtube.com/watch?v=X_AD-wwfpBs

## Settlers II Gold Edition coming to the Amiga (AGA)

- https://www.indieretronews.com/2025/08/settlers-ii-gold-edition-hot-news-as.html

## Amiga 40th Anniversary: A Celebration with Friends!

- https://www.youtube.com/watch?v=eJS5E4CPmpY
- Video shows many different computer models.

## Modernising the Amiga at Forty

- https://benjamin.computer/posts/2025-07-28-amiga40.html
- https://news.ycombinator.com/item?id=44719532

## Bernardo and AmigaOS 4 demos on his AmigaOne A1222+, part 2 - PaCommEx 2025

- https://www.youtube.com/watch?v=YqPtgxJP6OU

## Emulation Updates – Amiga Forever & WinUAE!

- Review by Hold and Modify
  - https://www.youtube.com/watch?v=By_UCyUu9kQ
  - He tried with Parallels Mac, there were error about DirectX
- https://www.amigaforever.com/news-events/af-11/
- https://www.amigaforever.com/kb/15-121
- Amiga Forever 11
- Does WinUAE changes affect AmiBerry, A500mini and AGS ?
- https://lunduke.locals.com/post/7084630/amiga-amiga-forever-and-c64-forever-11-released-https-www-amigaforever-com-news-events-af-11 has July 2025 coupon code
- https://forum.lunduke.com/t/amiga-c64-forever-11-released-lifetime-option-available-until-the-end-of-july/1974
- https://forum.lunduke.com/t/amigaweek-forever-in-progress/156/16

## Let's Talk About: Amiberry + AmigaOS 3.2.3!

- https://www.youtube.com/watch?v=wf9DP2wJL5Y
- https://amiberry.com
- https://github.com/BlitterStudio/amiberry
- https://www.hyperion-entertainment.com

## Amiga News with Amiga Bill

- 2025-05-29 Commodore Revived with New CEO, Krogharr Released, AmiKit In A Box, Rogurcraft on Steam & More
  - https://www.youtube.com/watch?v=FFSyw7Uvm_k
  - Commodore acquired for a 'low seven figure' price – CEO from retro community
    - https://www.tomshardware.com/video-games/retro-gaming/commodore-acquired-for-a-low-seven-figure-price-new-acting-ceo-comes-from-the-retro-community
    - https://news.ycombinator.com/item?id=44417417

## Doom Didn't Kill the Amiga (2024)

- https://www.datagubbe.se/afb/
- https://news.ycombinator.com/item?id=44455218

## Retro Collective: Can I Write an Amiga Game? Trying Blitz Basic in 2025

- https://www.youtube.com/watch?v=DES1oyCOSYs
- Related, other Blitz Basic 2 game: https://github.com/xet7/notegame

## Agar GUI library

- https://libagar.org
- https://aminet.net/package/dev/lib/agar-1.3.3-68k
- https://aminet.net/search?query=agar&ord=DESC&sort=date

## Learning from the Amiga API/ABI

- https://asm-basic-coder.neocities.org/rants/amigaapilearn
- https://news.ycombinator.com/item?id=44151086

## MorphOS at Qemu

- This is using MorphOS trial version, that only works at 30 minutes, then it will slow down.
  - My MorphOS/MorphOSBoot/Tools/ReqTool requires original hardware, it does not allow to register Qemu emulation hardware.
- Download MorphOS Live CD image from https://www.morphos-team.net/downloads
- Download openbios and start script from https://howinfo.github.io/morphos/morphos.zip
- This morphos.zip has:
  - openbios file
  - scripts to extract kernel from morphos iso and boot at Qemu
  - start.sh has PPC G4 hardware emulation
  - start2.sh has Pegasus hardware emulation
- This works with Qemu at any OS, like Windows/Mac/Linux etc.

## Bra and KET: String Interpolation in AmigaDOS

- https://www.datagubbe.se/braket/
- https://news.ycombinator.com/item?id=43447126

## Shell

1. Tips to AmigaShell
2. Listing directory, type dir
3. Changing to root directory of current drive, type :
4. Changing to previous directory, type /
5. Editing assing volumes is at s:user-startup
6. Example of adding additional path, when some already exists, or add new: assign C: SHARED: Add
7. To copy file, type: copy filename SHARED:
8. To move file, type: move filename SHARED:
9. SHARED: is external directory at USB stick of Amiga Game Selector, also visible at Windows/Mac/Linux
10. Other files may be in some harddisk file, that can be used only when mounted
11. These docs were written at Amiga Game Selector, at A500mini, using JanoEditor, Amiga.md markdown textfile transferred with RNOXfer, and via ssh committed to Git at Ubuntu.

```
git clone git@github.com:howinfo/howinfo.wiki

cd howinfo

# After changes:

git add --all

git commit -m "Updated Amiga.md"

git push
```

## Time NTP sync

1. To get webbrowser not complain about SSL/TLS certs, time needs to be set correctly.
2. From http://aminet.net download facts.lha
3. lha x facts.lha
4. Do not use installer, because it messed up booting Amiga Game Selector
5. (If you did mess up, remove REXX: from bottom of s:user-startup, and Facts from wb-startup)
6. Use Facts GUI. I added addr: ntp1.kolumbus.fi . Click Check, Click Adjust.
7. Use Workbench:Prefs/Time to set correct hour.
8. To make this easier, I selected Facts and Time icons, and at top menu right click Icons/Leave out, this shows icons at desktop.
9. TODO: There could be better ways to automatically set timezone, with ENV setting TZ: , help welcome.

## SSH

1. To transfer files with GUI, use Work:Web/RNOXfer/RNOXfer. Click top menu right click Icons/Leave out, this shows icon at desktop.
2. Download from http://aminet.net newest amigassh.lha
3. lha x amigassh.lha
4. cd amigassh
5. copy amigassh C:ssh
6. copy amigascp C:scp
7. copy amigasshd C:sshd
8. copy libcryptossh.library LIBS:
9. copy xterm-amiga C:
10. envarc:
11. makedir .ssh
12. cd .ssh
13. Copy your Linux directory content from .ssh/ directory to ENVARC:.ssh/ that is Workbench:Prefs/Env-Archive
14. move config ssh_config
15. Edit ssh_config, change private key paths to be: IdentityFile ENVARC:.ssh/id_rsa
16. TODO: When connected with SSH, and trying to edit text with nano, why it can not open xterm-amiga ?

Example ssh_config:

```
Host se
    Hostname 192.168.0.200
    User someone
    IdentityFile ENVARC:.ssh/id_rsa

Host jo
   Hostname server.example.com
   User ubuntu
   IdentityFile ENVARC:.ssh/id_rsa_ubuntu
```

Then connect to server:
```
ssh se
```

## Rexx programming language

- Amiga has AmigaRexx. Related, CGI web programming with Rexx: http://aminet.net/search?query=cgi
- There is also Rexx for OS/2, etc.
- https://repos.gmgauthier.com/gmgauthier/rexx-things

## Little things that made Amiga great

- https://www.datagubbe.se/ltmag/
- https://news.ycombinator.com/item?id=43450947
- https://news.ycombinator.com/item?id=25245206

## RGB2HDMI

- https://celso.io/posts/2025/03/10/rgb2hdmi/
- https://github.com/mlorenzati/pico-rgb2hdmi
- https://hn.algolia.com/?dateRange=all&page=0&prefix=false&query=RGB2HDMI&sort=byPopularity&type=story

## Amiga 600: From the Amiga No One Wanted to Retro Favorite

- https://dfarq.homeip.net/amiga-600-the-amiga-no-one-wanted/
- https://news.ycombinator.com/item?id=43380649

## Ambermoon

- https://github.com/Pyrdacor/Ambermoon-Advanced
- https://news.ycombinator.com/item?id=43529213

## Newest Hardware

- AROS compatible new hardware
  - AROS Summary of 2024
    - https://arosnews.github.io/aros-x86-summary-2024/
    - https://news.ycombinator.com/item?id=42569728
- Amiga USB-C power supply
  - https://retrousbpower.com
  - https://news.ycombinator.com/item?id=39224203
- Wifi Modem
  - https://www.amigalove.com/viewtopic.php?f=6&t=464
- New hardware: A500 Mini http://www.theamigamini.com
  - A500 mini, connect to Internet: https://github.com/howinfo/howinfo/wiki/NexDock
  - Note: Keyboard is really small and keys do not work! You plug real USB keyboard to type. This is A500 Mini, like C64 Mini, very small computer. AFAIK there is not yet A500 Maxi where keys work. There is C64 Maxi.
  - A500 mini is based on arm64 CPU and emulator. It has HDMI, USB etc ports, ready installed licensed games, etc. You can add more games as files.
  - Software:
    - Newest: Amiga Game Selector: Amiga 68040 distro for many platforms
      - https://www.amigagameselector.co.uk
      - A500mini version has Internet access with Amiberry
      - AmiBerry: Used at Amiga Game Selector. Amiga emulator distro for ARM CPUs etc
        - Try does newest AmiBerry on A500 mini bypass Linux 3.x kernel and access Internet directly like via USB Ethernet dongle, even when there are not drivers compiled into Linux kernel version, some forum post mentioned about that
        - https://blitterstudio.com/amiberry/
        - https://github.com/BlitterStudio/amiberry
      - Linux kernel tree for cross-compiling modules for The A500 Mini. Not usually needed, Amiga Game Selector has A500mini Internet Access
        - https://github.com/oleavr/rgl-a500-mini-linux-3.10
    - Pandory: Emulators etc for A500mini
      - https://github.com/emuchicken/pandory-a500
    - Old: Aminimiga
      - Unofficial 3rd party Amiga distro. It is not from manufacturers of A500 Mini. 
      - https://www.aminimiga.com
  - Reviews:
  - In English:
    - https://www.youtube.com/watch?v=YSQetuKeua8 A500 mini is for easy portability with all-in-one package, easier than Raspberry Pi+wires+emulator. That's why this reviewer will sell their Raspberry Pi 400 and only use A500 mini
    - https://www.youtube.com/watch?v=0Vivn-ek8WY All software
    - https://www.youtube.com/watch?v=h552-eR0cGA
  - In Finnish: https://www.youtube.com/watch?v=_0kPa3zxBL4

## Amiga Unix Wiki

- https://www.amigaunix.com/doku.php

## Amiga News

- Everything Amiga
  - https://www.everythingamiga.com

## Classic AmigaOS Programming: The Network

- https://www.edsa.uk/blog/classic-amigaos-programming-the-network
- https://news.ycombinator.com/item?id=43511128

## Coding

- Amiga Systems programming in 2023
  - https://www.markround.com/blog/2023/08/30/amiga-systems-programming-in-2023/
  - https://news.ycombinator.com/item?id=37389376
- Roguecraft Devs on Developing for Amiga in 2024
  - https://www.timeextension.com/features/interview-its-easy-to-get-a-bit-over-ambitious-roguecraft-devs-on-developing-for-amiga-in-2024
  - https://news.ycombinator.com/item?id=41089161
- Amiga ROM Kernel Reference Manual style reference of AmigaDOS/dos.library
  - https://github.com/thorfdbg/rkrm-dos
  - https://news.ycombinator.com/item?id=41766216
- https://github.com/MickGyver/vscode-amiga-blitzbasic/blob/main/README.md
- Haujobb Amiga Game Framework
  - https://www.dig-id.de/amiga/framework/
- Doom style Gloom Amiga Game Source Code
  - https://www.vintageisthenewold.com/amiga-doom-clone-gloom-source-code-available-on-github
  - https://github.com/earok/GloomAmiga
- MarkeyJester's Motorola 68000 Beginner's Tutorial
  - https://mrjester.hapisan.com/04_MC68/
  - https://news.ycombinator.com/item?id=42028756

## Amiga Disks

- Amiga Disk Reader
  - http://amiga.robsmithdev.co.uk
- http://nickslabor.niteto.de/new-adf-drive-firmware-0-621-with-amiga-file-system-support/

## Amiga X5000 review

- https://arstechnica.com/gadgets/2017/05/the-a-eon-amiga-x5000-reviewed-the-beloved-amiga-meets-2017/

## The Ultimate Amiga 500 Talk

- https://fahrplan.events.ccc.de/congress/2015/Fahrplan/events/7468.html

## A story about restoring and upgrading a Commodore Amiga 1000

- https://celso.io/posts/2025/01/26/the-first-perfect-computer/
- https://news.ycombinator.com/item?id=42865867

## Games

- Amiga Games Released in 2024 Index
  - https://www.lemonamiga.com/forum/viewtopic.php?t=19114
  - https://news.ycombinator.com/item?id=42560284
- Xenon 2: Megablast -Versions Comparison- Amiga, Atari ST, MS-DOS, Genesis and much more!
  - https://www.youtube.com/watch?v=-HwzSQ1WM-Q
  - https://lunduke.locals.com/post/6507656/sundaysounds-amiga-amigaweek-xenon-2-megablast-versions-comparison-amiga-atari-st-ms-do


## Spreadsheet

- https://en.wikipedia.org/wiki/Amiga_productivity_software#Database_and_spreadsheets

## Well-known Secrets of AmigaDOS

- https://www.datagubbe.se/adosmyst/
- https://news.ycombinator.com/item?id=39225332

## vamos - virtual Amiga OS

- https://github.com/cnvogelg/amitools/blob/master/docs/vamos.md

## A Clone of Deluxe Paint II Written in Python

- https://github.com/mriale/PyDPainter
- https://news.ycombinator.com/item?id=41073264

## AmiBerry

https://blitterstudio.com/amiberry/

1. Download binaries for bookwork-debian-bookworm-aarch64-rpi4 from https://github.com/BlitterStudio/amiberry/releases
2. Use executeable binaries at any Ubuntu 24.04 arm64 by installing these dependencies:
```
sudo apt -y install libsdl2* libserialport* libportmidi*
```
3. Then run amiberry:
```
./amiberry
```
For Workbench version you are using, to get working Installer, copy `Installer` from Installer.adf to `C:`

Warning about memory usage may be because of programming with FreePascal.

<img src="https://howinfo.github.io/ibrowse/amiberry-amigaos32.png" width="100%" alt="AmigaOS 3.2 at AmiBerry" />

## Amiga Minimig Ported to Tang Nano 20k FPGA

- https://github.com/harbaum/NanoMig
- https://news.ycombinator.com/item?id=40483882

## Open Source Amiga OS, original independent code: AROS

- AROS is Open Source version of AmigaOS
- Like FreeDOS is Open Source version of MS-DOS
- Like ReactOS is Open Source version of Windows
- For example, FreePascal code can be compiled for AROS, AmigaOS 3.x, AmigaOS 4.x, MorphOS etc. Amiga like operating systems are not necessarily binary compatible.

https://en.wikipedia.org/wiki/AROS_Research_Operating_System

Website: https://aros.sourceforge.io

Source code: https://github.com/aros-development-team/AROS

AROS Distros: https://aros.sourceforge.io/download.php

Nightly builds of AROS for some CPU/OS https://aros.sourceforge.io/nightly1.php

- AROS is Open Source, AROS kernel and OS and apps

- These are propietary, and have new releases at 2023 (or 2022):
  - AmigaOS 1.x, 2.x, 3.x for 680x0 CPU . Newest is 3.2 released in 2023 https://www.hyperion-entertainment.com/index.php/news
  - AmigaOS 4.x for PPC CPU https://www.amigaos.net
  - MorphOS for PPC CPU https://www.morphos-team.net . Buying license MorphOS app requires original hardware, it does not allow buying on Qemu.
  - AmigaForever https://www.amigaforever.com Windows .msi installer and GUI that can be bought, includes legal propierary Amiga ROM kenel files, diskette files .adf, harddrive files .hdf, AmigaOS 1.x-3.x for 680x0 and PPC
  - C64Forever https://www.c64forever.com , can be bought, C64 and other emulators, operating systems, games

## Icaros, most complete AROS distro

Most complete AROS distro is Icaros http://live.icarosdesktop.org . It can be run on for example Qemu x86 (or x86 VirtualBox 32bit VM). There is also hosted install Windows .cmd and Linux .sh scripts, depends do they work for someone. For some hardware, bare metal install may be possible, see docs .pdf at that Icaros.iso

Installing to Qemu:

1. Download Icaros from http://vmwaros.blogspot.com/p/download.html
2. Install Qemu: `sudo apt-get -y install qemu-system qemu-utils`
3. Create harddrive image:
```
qemu-img create -f qcow2 icaros.qcow2 80G
```
4. Create textfile `install.sh` with this text:
```
qemu-system-i386 -hda icaros.qcow2 -cdrom icaros-pc-i386.iso -boot d \
-smp 2 -m 1300M -usbdevice tablet \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
5. Create textfile `start.sh` with this text:
```
qemu-system-i386 -hda icaros.qcow2 -boot c \
-smp 2 -m 1300M -usbdevice tablet \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
6. Set files executeable
```
chmod +x *.sh
```
7. Start install:
```
./install.sh
```
8. When installing, wipe disk, reboot, install with existing partitions.

9. After install, shutdown Qemu, start with `start.sh`

***

News about Icaros and AROS:

- https://lunduke.substack.com/p/new-beta-release-of-amiga-inspired
- https://web.archive.org/web/20220630125603/https://lunduke.substack.com/p/new-beta-release-of-amiga-inspired

- https://www.youtube.com/watch?v=PtDiXhjSIfs

More AROS distros here:

- https://aros.sourceforge.io
- AROS source code https://github.com/aros-development-team
- AROS nightly builds for m68k/arm/ppc/i386/x86_64 , can be run on top of Linux https://aros.sourceforge.io/snapshots1.php

## Amiga hardware

https://en.wikipedia.org/wiki/Amiga

https://en.wikipedia.org/wiki/Amiga_models_and_variants


I currently have:
- Amiga 500, my first computer from 1989
- Amiga 1200
- A500 mini

But my Amiga monitor is small and display flickers (I don't have flicker fixes), and Amiga 1200 power supply is noisy, so I prefer to run Amiga Emulators on Linux.

## Open Source Amiga inspired Internet OS: Friend

- https://github.com/howinfo/howinfo/wiki/Friend

## Emulating Original Amiga Closed Source OS: Amiga Forever, and where it works

For Amiga: https://www.amigaforever.com

For C64: https://www.c64forever.com

It is cheap, and includes many versions of original Amiga OS to version 3.1, etc. 

Cloanto's Amiga Forever has .msi installer, and it can also create .iso for use at other Amiga emulators. Amiga Forever can be used these ways:

## Where AmigaForever Works

- Works: Installed to PC that has Win11 or Win10. But Windows laptops are noisy, AmigaForever/AmigaOS keeps fans running full speed.
- Works: On Mac (tested on M1 Air, macOS Ventura) => Parallels => Win11 arm64 where also amd64 software AmigaForever10.msi also works). M1 Air is silent.

## Where AmigaForever is NOT working: Wine/PlayOnLinux/CrossOverMac/CrossOverLinux

- Not working: With wine: `sudo apt install wine` and `wine AmigaForever.exe`. Would require installing IE8, not tried.
- Not working: on on Linux => [PlayOnLinux](https://www.playonlinux.com/en/) that has IE8 installed in same bottle so that Amiga Forever can be => Amiga Forever. AmigaForever starts, but display flickers too much or is blank when AmigaOS4 is running. 
- Not working: [CrossOver Linux/Mac/CromeOS](https://www.codeweavers.com/). Tested CrossOver Mac. Display flickers or is blank when AmigaOS running.
- Not working: Qubes OS Standalone Debian PVM better to install .bin installer, not .deb. At PVM options resize disk for example to 80GB both. If registration does not work, ask from linux-support at crossover dot codeweavers dot com about sending crossover-linux-license.zip , I got there this reply:

> From: CrossOver Linux
> Hi,
> Thank you for writing us. If your credentials fail to register crossover, you can try another approach.
> Completely quit CrossOver Download the license files attached.
> Once the files are downloaded and unarchived go to the following directory either with terminal
> or file explorer /opt/cxoffice/etc. Move the license files into that location.
>
> Relaunch crossover.
>
> If that also fails, try running the following command in terminal : sudo -H /opt/cxoffice/bin/cxregister
> note with this command you may need a root password.
> Regards,
> Codeweavers Support
>
> ATTACHMENT: crossover-linux-license.zip
> (type: application/zip; size: 615)

Edit startup script crossover.sh, there add:
```
/opt/cxoffice/bin/crossover
```
Install IE8 with English etc default settings to WinXP 32bit bottle. Do not check to install updates. Installers name fields can be left empty, and click next.
3. Rename IE8 bottle to AmigaForever
4. Change bottle wine configuration from some settings tab from WinXP to Win10
5. To same bottle install Amiga Forever .msi (and C64 Forever .msi if you have that).

## How to install AmigaOS4 to AmigaForever on Windows or Mac=>Parallels=>Windows

<img src="https://howinfo.github.io/amigaos4/Lunduke-Locals-AmigaOS4.png" width="100%" alt="AmigaOS 4" />

Installing and testing what works and what does not did take 2 days from me. With below info, it will be less of trial and error for you.

After each big install or update step, I did copy amigaos4.hdf to backup files number like 01-amigaos4-after-install.hdf, 02-amigaos4-after-update1.hdf, etc. Because if I mess up some step, I can go back to previous step. My goal was working .hdf where everything is installed. Each install step can take time, with many reboots of AmigaOS4.

When AmigaOS4 is running, you can window bigger or smaller by dragging from AmigaForever window bottom right corner.

Note: Emulating AmigaOS only works with AmigaForeverAmiga 4000 PPC. I did not get FS-UAE working, it does not have necessary PicassoIV, CyberStormPPC and other compatibility add-ons that AmigaForever has.

1. In AmigaForever, right click copy Amiga 4000 PPC template.
2. Rigght click rename template to new name like AmigaOS4.
2. Note: Do NOT change machine type, like amount of RAM, etc. It works only with original settings of Amiga 4000 PPC, PicassoIV graphics 1024x768, CyberStormPPC, 68040, no JIT, predefined WinUAE 32bit. Some Amiga software is not designed for more amount of RAM. If you change settings, when booting you get red screen of death.
2. Right click AmigaOS4 template. At Media tab, create for DH0: new external .hdf hard disk file size 4000 MB (bigger would not work) to Shared/hdf directory. Add to CD0: external ClassicInstall-53.71.iso . Add to DH1: some external Shared directory that is originally empty, like C:\Users\Public\Documents\Amiga Files\Shared\AmigaOS4
3. Play AmigaOS4 template, it boots from ClassicInstall-53.71.iso
4. Edit harddisk: Use cyberstormppc.device, Add l:SmartFilesystem, change type as SFS and add that SFS type number that is in ClassicBootGuide.PDF file that is in same .lha file where ClassicInstall-53.71.iso was. Save to disk, and let it reboot.
5. Change keyboard, language, time zone.
6. Start install. Quick Format disk, disk name for example OS4 . Select PicassoIV graphics card. Keep floppy fix. Do not install IDEFix.
7. At Windows, install 7zip , it is faster and more reliable for unarhiving .lha files that Amiga unarchivers.
8. To Shared directory at Windows side, download with Firefox/Chrome to different directories 1, 2, 3:
- To directory 1: AmigaOS 4.1 Final Edition Update 1
- To directory 2: AmigaOS 4.1 Final Edition Update 2
- To directory 3: AmigaOS 4.1 Final Edition Update 2 Hotfix
9. Extract those .lha files in their directories 1, 2, 3
10. At AmigaOS4, install from directories 1, 2, 3 in that order those updates, and after each update and reboot run that fixfonts command if it recommends, write it down and remember to run it after each reboot.
11. At bottom of AmigaForever window, insert ClassicInstall-53.71.iso . Install Extras software, if you like some.
12. From https://www.ibrowse-dev.net download and install newest AmiSSL PPC and MUI, and reboot. AmigaForever includes older IBrowse webbrowser, so you can use that if you like, I did buy newest version. Other webbrowsers do not work well, they are not usable: OWB does not work with SSL, NetSurf is too slow, Odyssey from os4depot does not have enough RAM to start (AmigaForever Amiga 4000 PPC emulation does not work with more RAM or different settings).
13. I download and installed shareware image etc datatypes from https://www.warpdt.co.uk/download.php and will later buy them, because I like viewing PNG, WebP etc with webbrowser etc.

## Other Amiga Emulators

- Windows: https://www.winuae.net
- Linux etc: https://fs-uae.net

## Newest Closed Source AmigaOS 3.2.2 update for Classic Amiga 680x0

Can be bought here:
- Requires buying 3.2 CD from local Amiga dealer and using key from CD to download update. 
- https://www.hyperion-entertainment.com/index.php/news/1-latest-news/290-amigaos-42-for-all-classic-amigas-released-and-available
- https://www.hyperion-entertainment.com/index.php/news

There are:
- ROM chips for Classic Amiga 680x0 hardware
- ROM files for emulators, like AmigaForever/WinUAE/FS-UAE
- AmigaOS 3.2 install

## Newest Closed Source AmigaOS 4.x for PPC

Newest Closed Source AmigaOS 4.x is for PPC. It can be bought here:
https://amigaos.net/content/4/where-buy

It's possible to use Amiga Forever template of Amiga 4000 PPC, clone it, and install AmigaOS 4.x there.

## Newest Closed Source MorphOS for PPC

https://en.wikipedia.org/wiki/MorphOS

https://morphos-team.net

Compatible PPC hardware: https://morphos-team.net/hardware

Running MorphOS trial on Qemu:
- http://zero.eik.bme.hu/~balaton/qemu/amiga/
- https://web.archive.org/web/20211224082543/http://zero.eik.bme.hu/~balaton/qemu/amiga/

But in Qemu it's time-limited trial (maybe to 30min or 1h). Registration MorphOS app does not allow to register and buy MorphOS, because it detects Qemu, they only allow running on real hardware. And it's hard to get real hardware. Best hardware for MorphOS is most likely Mac Mini G4 PPC with ATI Radeon graphics card (Nvidia is not supported), because Mac Mini is small and can be connected to external monitor. I do have Mac PowerBook G4 PPC, but it has Nvidia graphics, it can not run MorphOS.

## Software for AmigaOS

Newest software:
- http://aminet.net

Old Amiga 680x0 software:
- https://archive.org/details/softwarelibrary_amiga
- https://archive.org/details/tosec-20161111-commodore-amiga

## Programming for Amiga

- Programming languages
  - http://aminet.net/tree?path=dev
- Blitz Basic
  - https://en.wikipedia.org/wiki/Blitz_BASIC
  - http://aminet.net/dev/blitz
  - https://github.com/blitz-research
  - https://github.com/AmiBlitz
  - https://github.com/earok/BlitzBasicDemos
  - https://github.com/earok/SpaceMan
  - https://github.com/SparkFountain/blitz-basic-script-full-stack
  - VSCode Blitz2 syntax add-on https://marketplace.visualstudio.com/items?itemName=mickgyver.amiga-blitzbasic2
- Pascal
  - [Pascal](Pascal)
  - Turbo Rascal
    - https://lunduke.substack.com/p/turbo-rascal-pascal-compiler-and
    - https://web.archive.org/web/20220512042131/https://lunduke.substack.com/p/turbo-rascal-pascal-compiler-and?s=r
  - Lazarus/FreePascal
    - Other platforms
      - CrossCompiling https://github.com/LongDirtyAnimAlf/fpcupdeluxe/releases
      - https://www.lazarus-ide.org
      - https://www.freepascal.org
      - https://wiki.freepascal.org 
    - https://wiki.lazarus.freepascal.org/Amiga
    - https://wiki.freepascal.org/Amiga
    - https://wiki.freepascal.org/List_of_Amiga_software_written_in_Free_Pascal
    - https://wiki.freepascal.org/Amiga_Legacy_Support
    - http://fpcamigawiki.alb42.de/index.php?title=Main_Page
    - Online compiler
      - AmigaOS 1.x http://home.alb42.de/fpamiga13/
      - AmigaOS 3.x/4.x/AROS/MorphOS http://home.alb42.de/fpamiga/
    - FreePascal
      - m68k https://blog.alb42.de/fpc-amigaaros-m68k/
      - AmigaOS 4.x https://blog.alb42.de/fpc-amigaos-4/
      - AROS https://blog.alb42.de/fpc-aros/
      - MorphOS https://blog.alb42.de/fpc-morphos/
      - CrossCompiler in Docker https://blog.alb42.de/2021/03/14/docker-direct-compile-and-aros-update/
- C
  - Darkest Hour Halloween Game
    - https://github.com/xet7/darkesthour
    - Includes Linux to Amiga crosscompiler, C compilers for many other OS etc   
  - Amiga GCC https://github.com/bebbo/amiga-gcc
- Nim
  - https://nim-lang.org
  - https://github.com/Nadrin/nim-amigaos

## Webbrowsers

- Various web software http://aminet.net/comm/www
- Open Source
  - Netsurf
    - http://www.netsurf-browser.org
    - AmigaOS 3 https://ci.netsurf-browser.org/builds/amigaos3/
    - AmigaOS 4 https://ci.netsurf-browser.org/builds/amiga/
    - Available for:
      - Linux, Windows, RISC OS, Haiku, BeOS, Amiga, Atari http://www.netsurf-browser.org/downloads/
      - Redox OS, made with Rust, includes Netsurf:
        - https://www.redox-os.org
        - Download newest Redox OS from passed build here https://gitlab.redox-os.org/redox-os/redox/-/jobs and there download Artifacts
       - Run in Qemu https://doc.redox-os.org/book/ch02-02-try-vm.html or boot from USB stick
  - Gemini
    - AmiGemini http://aminet.net/search?query=AmiGemini
    - Other Gemini browses for other OS https://gemini.circumlunar.space
  - AWeb
    - http://aminet.net/search?query=aweb
    - https://github.com/matjam/aweb
    - AWeb is also included in Amiga Forever AmigaOS 3.x
  - Lynx
    - http://aminet.net/search?query=lynx
  - Elinks
    - For MorphOS http://aminet.net/search?query=elinks
  - Timberwolf, Amiga version of Firefox
    - https://github.com/xet7/timberwolf
    - https://amigaos.net/software/53/timberwolf-browser
- Closed Source
  - IBrowse https://www.ibrowse-dev.net
  - For AmigaOS 4.x https://amigaos.net/software-type/3/internet

## Music players

- Music
  - http://aminet.net/tree?path=mods
- Music playing and editing software
  - http://aminet.net/tree?path=mus
  - For Linux, search packages for `tracker`, like `sudo apt-cache search tracker`
  - Maybe VLC can also play .mod/.med/.s3m, `sudo apt install vlc`
- Bassoon Tracker, web based Amiga mod etc player
  - https://github.com/steffest/BassoonTracker
  - Also included in FriendOS https://github.com/howinfo/howinfo/wiki/Friend

## Amiga at Android

- Amiga Forever Essentials https://play.google.com/store/apps/details?id=com.cloanto.amigaforever.essentials
- Warning: Happened to me, that when I bought Amiga Forever Essentials on Android phone, Android did not let me use file manager or Amiga emulator to load those ROM files etc from Amiga Forever Essentials directory. So most likely it is better to buy full Amiga Forever and from it to transfer ROM, .adf or .hdf files to Android phone or tablet to directory where Amiga Emulator software can load those files. I have not yet asked AmigaForever about this, because I also have full AmigaForever.

## Other Raspberry Pi distros

- AmiBerry: Amiga emulator distro for Raspberry Pi
  - https://blitterstudio.com/amiberry/
  - https://github.com/BlitterStudio/amiberry
- AROS nightly builds for m68k/arm/ppc/i386/x86_64 , can be run on top of Linux https://aros.sourceforge.io/snapshots1.php
- x86 emulator for Raspberry Pi:
  - https://ptitseb.github.io/box86/
  - https://github.com/ptitSeb/box86  
- [Ubuntu Touch SmartPhone OS](https://ubports.com) version for [Raspberry Pi 3](https://ci.ubports.com/job/rootfs/job/rootfs-rpi/)
- [FreePascal Operating Systems](https://wiki.freepascal.org/Operating_Systems_written_in_FPC) like [Ultibo Core for Raspberry Pi](https://wiki.freepascal.org/Ultibo_core) at https://ultibo.org , direct access with FreePascal to hardware without complexities of Linux
- Raspberry Pi OS https://www.raspberrypi.com/software/
- RISC OS on Raspberry Pi etc, has Netsurf webbrowser:
  - RISC OS Direct, that has a lot of extra software https://riscosdev.com/direct/
  - RISC OS https://www.riscosopen.org/content/downloads
- Ubuntu https://ubuntu.com/download/raspberry-pi
- Puppy Linux for Raspberry Pi, based on Raspbian Buster armhf 32-bit Raspup 8.2.1 https://puppylinux-woof-ce.github.io
- Windows 11 for Raspberry Pi 4 https://www.tomshardware.com/how-to/install-windows-11-raspberry-pi
- Windows 11 in VirtualBox https://blogs.oracle.com/virtualization/post/install-microsoft-windows-11-on-virtualbox

Windows 8/10/11 Product key in Linux:
```
sudo strings /sys/firmware/acpi/tables/MSDM
```
In Windows cmd.exe:
```
wmic path softwarelicensingservice get OA3xOriginalProductKey
```

## Other OS

- ReactOS, how to install https://github.com/howinfo/howinfo/wiki/ReactOS

## ixemul

This webpage mentioned ixemul. Can someone add links, where is more info about it? How to install and use it? What is history behind it? Some software at Aminet uses ixemul. Or is there even article, interview or something else about ixemul from Lunduke or someone else? Maybe figure out during AmigaWeek.

https://mjg59.dreamwidth.org/67402.html

https://github.com/bebbo/ixemul


## Amiga Video Toaster Tips

- https://gekk.info/articles/amiga-toaster.htm
- https://news.ycombinator.com/item?id=43975469
