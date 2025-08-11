## T2 SDE Linux and Unix Wars

- Distro website: https://t2sde.org
- It is worth it to contribute to T2SDE distro, that has working Linux kernel for many CPUs, and it's possible to crosscompile from amd64 to many CPU architectures.
- Distro and Linux kernel development at YouTube: https://www.youtube.com/@MoreReneRebe
- Music Accounts of T2SDE maintainer:
  - https://suno.com/@enchantingsamplingartists895
  - https://suno.com/@hardheadedsongs112
- Favorite Songs:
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
- Songs: https://github.com/rxrbln/t2sde/issues/180 . If possible, donations recommended, because maintainer of T2 SDE Linux is fixing Linux to work at many CPU architectures. Original maintainers of Linux often break many architectures of Linux by doing "cleanups" and removing architectures and working drivers like PPC network drivers. Only T2SDE has crosscompiling Linux to this many CPU architectures. Also, often some architectures are also removed from Qemu, so it's not possible to use Qemu to compile, and some CPU architectures are very slow, so crosscompile with additional patches from T2SDE is only way to get working Linux distro for this many CPUs.
- If would like to download, use OBS Studio to record part of screen and computer audio, showing lyrics
- Or if you have paid for Lunduke Locals, use Firefox AddOn Video DownloadHelper to download video with lyrics from https://lunduke.locals.com/post/6091197/sundaysounds-t2-sde-linux-v20-https-github-com-rxrbln-t2sde-issues-180 . Downloading does not yet work if using FireJail sandboxing like at https://github.com/howinfo/howinfo/wiki/Firefox , so downloading works only without FireJail sandbox, I try sometime to figure out correct FireJail settings for Video DownloadHelper.

## About T2 Linux and music

- https://lunduke.locals.com/post/7166405/t2-t2sde-linux-t2-linux-progress-t2-linux-is-the-only-distro-where-is-all-linux-drivers-f

#### T2 Linux progress

https://lunduke.locals.com/post/7166405/t2-t2sde-linux-t2-linux-progress-t2-linux-is-the-only-distro-where-is-all-linux-drivers-f

2025-08-11 Done and In Progress:

- [X] All Linux CPU architectures and drivers
- [X] Large amount of most up-to-date software available: XFCE desktop, Wayland, many programming languages, etc
- [X] .iso images for installing to many CPU architectures
- [X] Text-based installer like BSD, adds root user account
- [X] Possible to build from source from x86_64 with Cross-Compiling to all CPU platforms musl or glibc .iso images
- [X] Possible to build additional software from source, like Gentoo
- [X] HTML and PDF docs https://t2sde.org/documentation/
- [ ] A way to update, like apt-get update binary package
- [ ] GUI installer
- [ ] User friendly default settings, like mainstream distros

[T2 Linux](https://t2sde.org) is the only distro where is all Linux drivers for all CPU architectures. Maintainer at Germany has restored all drivers that Linus Torvalds dev group has deleted, so there are working drivers for retro mac wifi, Itanium CPU, etc. 

I have paid subscription to his YouTube and Twitch. Most daily content is at Twitch.

- https://www.youtube.com/@MoreReneRebe/videos
- https://www.twitch.tv/t2sde/videos
- https://www.patreon.com/renerebe

#### T2 Music album

Previously I linked to some music T2 maintainer made with Sono AI, here: https://github.com/howinfo/howinfo/wiki/FOSS-Songs
How there music sounds has maybe changed, some sound different.

But there is something a lot better. He has made album, where the music quality of music lyrics, etc is very very high. Preview of that album music is here:

- https://reticulatingsplin.es

I did buy that album from Bandcamp, where I downloaded album in very many audio formats. Currently I'm listening FLAC high quality version at VLC playlist while coding at Kubuntu. This is very cool very high quality music!

I recommend supporting T2 developer by subscribing to Twitch, buying album, contributing to code, etc. T2 developer has also talked that he may start developing microkernel with those existing Linux drivers. This is the most important project to support, because both Linus Torvalds Linus kernel and Windows are deleting drivers:

- https://nerds.xyz/2025/06/microsoft-driver-removal-windows-update-legacy-hardware-breaking/
- https://news.ycombinator.com/item?id=44330422

I have not yet find working external touch screen drivers for macOS 26 beta. My external touch screen only works at Linux, [Win11](Win11) and [Android](Android). [Win11](Win11) and [macOS](Apple) has so limited amount of hardware support, so [T2 Linux](https://t2sde.org) is very important to support. [T2 Linux](https://t2sde.org) has working wifi for retro Mac, support for Itanium CPUs, SPARC, Big Endian, etc, that he has tested and fixed. Linux Torvalds Linux often breaks many CPU platforms with some random refactoring changes.

Ubuntu dropped support for all existing [RISC-V](RISC-V) hardware:

- https://www.omgubuntu.co.uk/2025/06/ubuntu-riscv-rva23-support
- https://news.ycombinator.com/item?id=44431828

Following Google's pulling back of the Android source tree, alternative Android operating systems are either changing tact, shutting down, and undergoing a reformation:

- https://rumble.com/v6x696k-calyx-says-time-out-musings-about-android-custom-roms.html
- https://lunduke.locals.com/post/7172970/noooooooooooooooooo-following-googles-pulling-back-of-the-android-source-tree-alternative-andr
- This Android has all source code: https://iode.tech
- [Android](Android)

## OpenBSD

- https://www.openbsd.org/lyrics.html
- To download, maybe use:
  - FTP with FileZilla
  - Firefox AddOn DownThemAll!

## SuSE

- https://www.youtube.com/watch?list=PL6sYHytyKN2-X93TurF3JptW8qSVm0DzA
- Download them with yd command https://github.com/howinfo/howinfo/wiki/YouTube
```
yd https://www.youtube.com/watch?list=PL6sYHytyKN2-X93TurF3JptW8qSVm0DzA
```

## Arch Linux

- https://www.youtube.com/watch?v=Dw-2IHEjylk
