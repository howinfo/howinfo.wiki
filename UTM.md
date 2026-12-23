## UTM 5 brings snapshots and disposable VMs to Apple Virtualization

- https://github.com/utmapp/UTM/releases/tag/v5.0.8
- https://news.ycombinator.com/item?id=51018472

## Description

With UTM, it is possible to run Win11 arm64, Linux etc at macOS.

UTM is based on Qemu, has additions for Win11 support etc.

## Install UTM from Mac App Store, and install Win11 arm64

1. Easiest way to install, is to download [UTM](https://apps.apple.com/us/app/utm-virtual-machines/id1538878817?mt=12) and [CrystalFetch](https://apps.apple.com/us/app/crystalfetch-iso-downloader/id6454431289?mt=12) from Mac App Store.
2. Use CrystalFetch to download and build newest Win11 arm64 .iso
3. Install using UTM, select Win11 arm64 iso, I added RAM to be 8 GB for VM, using 4 cores, 200 GB disk at growable .qcow2 image
4. If you have Win11 arm64 license, add it, when installing Win11.
5. Otherwise, select Win11 Home or Win11 Pro. Win11 Pro can create local account, no need to login with Microsoft Account.
5. It will also install some UTM integration tools with installer wizard to Win11, so that screen resolution changes with Win11 VM window size, shared folders, etc.
6. If sometime Windows get stuck for too long time, stop VM, and start it again.

## Installing UTM and CrystalFetch from Source

It is also possible to install UTM and CrystalFetch from source, but that is too many steps:

https://github.com/utmapp/UTM

https://github.com/TuringSoftware/CrystalFetch

## Using Parallels Win11 arm64 license at UTM does not seem to activate yet

1. I did buy Win11 arm64 from Windows MS Store, with my hotmail account, when running on Parallels.

2. I looked what is Win11 key, with Jellybean Keyfinder.

3. I installed Win11 arm64 to UTM, with that Win11 key.

4. Now Win11 arm64 does not activate. I have selected troubleshoot, having hardware changes, selecting that I use that Parallels Win11 computer with checkbox, but it does not work and does not activate, it shows text try again later. I have tried again later, many times.

5. At previous install, I selected Windows Home, and now I'm trying again with 2nd install as Windows Pro.

It could be, that:

a) I would need to have retail license, of Windows 10 Pro license, to be able to move it

b) Or just buy Win11 license from Windows MS Store again, when I have money for that

c) Or maybe have any retail Windows license

d) or install slower Windows amd64 version

https://oofhours.com/2022/04/12/microsoft-will-let-you-run-windows-11-on-an-m1-mac-but-they-wont-support-it/

I'm trying to find is there any newer info about Win11 arm64 activation.
