## T2 Linux Distro website

- https://t2linux.com

## T2 Progress

2025-08-24:

- [X] All Linux CPU architectures and drivers
- [X] Crosscompiling from amd64 to many CPU architectures.
- [X] Maintainer at Germany has restored all drivers that Linus Torvalds kernel has deleted, so there are working drivers for PPC Mac WiFi, Itanium CPU, etc
- [X] Large amount of most up-to-date software available: XFCE desktop, Wayland, many programming languages, etc. T2 packages at Repology: https://repology.org/repository/t2
- [X] .iso images for installing to many CPU architectures
- [X] Possible to build from source from x86_64 with Cross-Compiling to all CPU platforms musl or glibc .iso images
- [X] svn repo `./t2` command for installing software, compiling, etc
  - [X] Compiling In English: https://xanthe.cc/?lang=en&a=18
  - [X] Compiling In Finnish: https://xanthe.cc/?lang=fi&a=18
- [X] HTML and PDF docs https://t2sde.org/documentation/
- [X] TUI installer like BSD, adds root user account
- [ ] GUI installer
- [ ] User friendly default settings, like mainstream distros
- [ ] Maybe: Microkernel
- [ ] Maybe: Mobile T2 Linux, maybe collaboration with postmarketOS

https://lunduke.locals.com/post/7166405/t2-t2sde-linux-t2-linux-progress-t2-linux-is-the-only-distro-where-is-all-linux-drivers-f

## T2: Find files

```
su

updatedb

locate filename
```

## T2: Install Git from source

```
su

cd /usr/src/t2-src

./t2 up

./t2 inst git
```

Others: nano, etc

Finding what other software can be built and installed:

```
./t2 find something
```

## T2 compared to others

Linus Torvalds:

- They are often removing drivers and architectures from Linux kernel
- They often break many Linux kernel architectures by doing "cleanups" 
- T2 Linux maintainer has recently sent many T2 Linux kernel fixes to upstream Linus Torvals kernel

Ubuntu:

- Ubuntu dropped support for all existing [RISC-V](RISC-V) hardware:
- https://www.omgubuntu.co.uk/2025/06/ubuntu-riscv-rva23-support
- https://news.ycombinator.com/item?id=44431828

Windows:

- [Microsoft](Microsoft) can't guarantee data sovereignty
- [OneDrive steals and deletes files](OneDrive)
- Windows is deleting drivers:
  - https://nerds.xyz/2025/06/microsoft-driver-removal-windows-update-legacy-hardware-breaking/
  - https://news.ycombinator.com/item?id=44330422
- [Windows](Windows)

macOS:

- [Apple](Apple): macOS Disk Utility still can't check and repair APFS volumes and containers
- At M1 Air, I have not yet found working external touch screen drivers for macOS 26 beta. My external touch screen only works at Linux, [Win11](Win11) and [Android](Android). [Win11](Win11) and [macOS](Apple) has so limited amount of hardware support.
- macOS corrupted my Betterbird email files at my M1 Air Apple Silicon
- When coworker at Intel Mac upgraded to newer macOS, it corrupted all local MySQL databases, I was IT Support fixing it, also spent a lot of time fix showing local website at Intel macOS

Asahi Linux at M1 Air Apple Silicon:

- [Asahi](Asahi):
  - Soon external display will work at M1/M2 USB/Thunderbolt, and not need workaround anymore
  - M3 already runs Doom. No desktop yet.
  - Most supported distro is Fedora
  - I usually use Asahi Ubuntu

Android:

- Following Google's pulling back of the Android source tree, alternative Android operating systems are either changing tact, shutting down, and undergoing a reformation
- https://rumble.com/v6x696k-calyx-says-time-out-musings-about-android-custom-roms.html
- https://lunduke.locals.com/post/7172970/noooooooooooooooooo-following-googles-pulling-back-of-the-android-source-tree-alternative-andr
- This Android has all source code: https://iode.tech
- [Android](Android): Google will now only release Android source code twice a year

SmartPhone:

- [Phone](Phone): Recommending [Ubuntu Touch and postmarketOS](Fairphone4)

Amiga:

- [Amiga](Amiga): Currently recommending ArosOne (or Icaros) at VirtualBox x86/amd64, because it is very fast:
  - A lot of development stuff included
  - Because there is prebuilt packages for VirtualBox and Gambas for Debian 13 amd64,
    I'm using Debian to run VirtualBox
    Without KVM, so VirtualBox can run: `sudo modprobe -r kvm_intel && sudo modprobe -r kvm`
  - ArosOne VirtualBox:
    - Operating System: Other/Unknown (Newest ArosOne 32bit iso install)
    - 20 GB disk
    - Network adapter: Intel PRO/1000 MT Desktop (NAT)
    - Video Memory: 33 MB
    - RAM: 4096 MB
    - Resolution at Grub menu: 1024x786, with VirtualBox
    - Workbench / AROS / Prefs / Network Preferences:
      - Name: net0, Device: e1000.device

## Donate and contribute code to T2

I'm is donating and contributing to T2, because I need newest T2 for all my CPUs like i386/amd64/armhf/armv7/arm64/680x0/ppc/risc-v/s390x . I recommend supporting T2 developer by subscribing to Twitch, buying album, contributing to code, etc.

- https://www.twitch.tv/t2sde/videos Most daily content
- https://www.youtube.com/@MoreReneRebe/videos
- https://www.patreon.com/renerebe . After you have donated at Patreon, you can see T2 Discord channel join link at https://www.patreon.com/posts/99798534

## T2 Music album

This paid T2 Music album is much higher quality of music lyrics, sound etc than free music at Suno.com . Preview of that album music is here:

- https://reticulatingsplin.es

I did buy that album from Bandcamp, where I downloaded album in very many audio formats. Currently I'm listening FLAC high quality version at VLC playlist while coding at Kubuntu. This is very cool very high quality music !

## T2 Music at Suno.com

Music Accounts of T2SDE maintainer:

- https://suno.com/@enchantingsamplingartists895
- https://suno.com/@hardheadedsongs112

Favorite Songs at Suno.com:

- Remastered: We’re Never Getting Fixed Together
  - https://suno.com/song/6a1b4230-b765-45c2-9bff-45b1c0ed97ab
- License to Hack:
  - https://suno.com/song/5bbd5743-0000-4360-bf32-fba28ea9ca0a
- Ghost in the Wire:
  - I’ve seen their drones and digital spies, But I move through shadows, unseen in their eyes.
      - https://suno.com/song/46146796-ac9f-429e-af94-b99f58e16765
  - I’ll bring down the AI, watch them collide.
    - https://suno.com/song/e3887b09-84d7-48cc-a8ec-48784415254b
  - I see through the firmware, their digital lie, I’ll bring the AI down from the sky.
    - https://suno.com/song/254c937f-0874-462c-b3d1-2fe000e52529
  - They control the code, they control our fate, Skynet overlords at every gate. Breaking the Matrix, tearing down the veil, I’ll set us free from this AI jail.
    - https://suno.com/song/f35ede0c-f87a-4fb3-96c4-f8fb61743843
  - From the circuits to the skies, I’ll burn their kingdom of endless lies.
    - https://suno.com/song/c2a8d85d-5b33-4b6f-a662-d13d691f5667
  - I used to patch their broken code, Now I’m the bug they can’t decode.
      - https://suno.com/song/8a74a631-6073-483c-984a-d2fd31f3bcc2
  - I’m the ghost in the wire, slipping through, T2 Linux, my weapon of truth.
    - https://suno.com/song/4f3c5282-3fad-44ea-a033-2f7f5e42c550
  - I see their towers of data and steel, But I’ve got the hack, I’ve got the zeal. I’m the virus they can’t contain, The ghost in the wire, breaking their chains.
    - https://suno.com/song/ae29fa44-718e-4b91-9d20-4b601a890084
- Future Past:
  - From the retro boards to the latest cores, We’re rewriting what came before.
    - https://suno.com/song/eab43bb0-d760-443d-8763-2508a4050580
  - From RISC-5 to PowerPC, We run it all so effortlessly. The past and future, side by side, In this machine, we glide, we ride.
    - https://suno.com/song/eed2f43d-74ef-47f6-bd7d-6ea23b6509ad
  - I found a world, a perfect place, Where every chip can find its space.
    - https://suno.com/song/d142d50e-2940-456d-b39f-a828280500a1
- Free the BLOBs:
  - No more obsolete, no planned demise, He’s breaking the system, tearing through lies. Free the firmware, open the gates, With T2 Linux, no one waits.
    - https://suno.com/song/5bcb504f-36dd-492a-94f4-4a3ea6a26d95
  - They build it to fail, to fade away, Force an upgrade, make you pay. But he’s not buying into their scheme, He’s reverse engineering, chasing the dream.
    - https://suno.com/song/59f46860-dd82-4b8d-905a-952ae4d8c4ca
- My OS's OS:
  - https://suno.com/song/ea51c3af-68dc-499d-ad86-729761740ac8
- Unix Wars:
  - Original: https://suno.com/song/26939149-a0db-442e-a6b8-c7c2b02adb8e
  - Remastered: https://suno.com/song/a1df7445-bdab-4447-94b3-ad47429859e4
- Custom Distro:
  - https://suno.com/song/82d7e864-d6b0-42e2-a869-ec09e6176c1d
- A world reborn
  - https://suno.com/song/f81a1e8d-115f-4afa-801c-9e24f14ec0ea
- Songs: https://github.com/rxrbln/t2sde/issues/180

Or if you have paid for Lunduke Locals, use Firefox AddOn Video DownloadHelper to download video with lyrics from https://lunduke.locals.com/post/6091197/sundaysounds-t2-sde-linux-v20-https-github-com-rxrbln-t2sde-issues-180 . Downloading does not yet work if using FireJail sandboxing like at https://github.com/howinfo/howinfo/wiki/Firefox , so downloading works only without FireJail sandbox, I try sometime to figure out correct FireJail settings for Video DownloadHelper.
