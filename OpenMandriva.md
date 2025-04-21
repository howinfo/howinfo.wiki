## 1) RPM Resource

https://lunduke.locals.com/post/6536137/openmandriva-notes-1-rpm-resource-for-those-of-you-coming-over-from-a-deb-based-system-such

It is possible to install rpm package at file manager with GUI, by using:

a) double click
b) right click menu option

For those of you coming over from a DEB based system, such as myself, you might find this site useful:

https://rpmfind.net/linux/RPM/index.html

It often includes RPMs for OpenMandriva that are not found in the standard OpenMandriva package repository.

For example, the one of the standard linux diagnostic tools that used to be part of ANY distro: sysstat. It's not in the default install, not in the standard package repo, and is difficult to build from scratch if you can't figure out what build packages need to be in place. Well, you'll happily find an RPM for it right here.

Also, mercifully, dnf has a similar syntax for installing local RPMs, as debian has with the dpkg command:

instead of:
```
dpkg -i ./package-name.deb
```
it's
```
dnf install ./package-name.rpm
```

## 2) Useful console tools from Debian

https://lunduke.locals.com/post/6536161/openmandriva-notes-2-useful-console-tools-from-debian-ive-managed-to-port-my-console-status

I've managed to port my console status panel to OpenMandriva:

- Ansiweather was a binary download from the project github
- mpstat was an RPM install of sysstat from rpmfind.net
- duf was a release download from the project github
- acpi was installed directly from the dnf / OpenMandriva package repos.

## 3) Something like build-essential at Ubuntu

https://lunduke.locals.com/post/6536161/openmandriva-notes-2-useful-console-tools-from-debian-ive-managed-to-port-my-console-status

To do local builds of projects, there is no "build-essential" package, like there is on debian and ubuntu. You'll need the following:
  - musl - available directly from the dnf repository
  - glibc-devel.rpm - available from rpmfind.net here: https://rpmfind.net/linux/RPM/openmandriva/5.0/x86_64/main/testing/glibc-devel-2.39-1.x86_64.html
  - kernel-headers - available from the dnf repo, a prereq for the rpm above
  - lib64crypt-devel - also available from the dnf repo, and a prereq for the glibc-devel rpm.

## 4) BASIC implementations

https://lunduke.locals.com/post/6536462/openmandriva-notes-4-basic-implementations-i-cannot-get-freebasic-working-due-to-comp

I cannot get FreeBASIC working, due to compatibility problems with the ncurses and libtinfo libraries. I've tried about six different "fixes" but none of them work. Also, there's no RPM for the ncurses-compat-libs specifically for OpenMandriva, and the ones for RHEL and Fedora 41 won't install because of dependency issues...

HOWEVER, I was able to build and excecute QB64! So, there's that. For the build to succeed, I had to install gcc-c++, so that the script had the "g++" command available to it. After that, it worked perfectly.

A: check out arch repos if I remember correctly mandriva ( before open mandriva) was based on a slowed down version of arch slowed as in making sure things were stable before release. the AUR was not included by default but could be added.

## 5) Video Production Successful

https://lunduke.locals.com/post/6536945/openmandriva-notes-5-video-production-successful-using-obs-and-a-few-obs-plugins-all-provid

Using OBS and a few OBS plugins all provided via FLATPAK, recording a basic video was easy enough.

Using KDENLive (pre-installed), rendering the mkv to MPEG was a minor challenge, because I had to go fishing for proper x264 and x265 RPM packages for OM Rock. Once I found those, the problems fixed themselves.