## ReactOS Week Forever

- https://forum.lunduke.com/t/react-os-does-it-make-sense/1033/14
- [Forever](Forever)
- [X] Screenshot
- [X] How to download ReactOS 32bit and 64bit nightly builds
- [X] How to compile ReactOS 32bit at Ubuntu 24.10 amd64
- [ ] How to compile ReactOS 64bit at Ubuntu 24.10 amd64
- [ ] How to compile ReactOS ARMv8 https://reactos.org/wiki/AArch64
- [X] Mirror of ReactOS compatible software
- Translate remaining English texts to Finnish:
  - [ ] ReactOS, In Progress
    - [ ] 2026 https://github.com/reactos/reactos/pull/9066
    - [X] 2017 https://github.com/reactos/reactos/pull/218
  - [ ] Lazarus
  - [ ] Gambas Basic

## LiberNT: ReactOS fork targeting Win11 compatibility

<img src="https://howinfo.github.io/LiberNT/LiberNT.png" width="100%" height="auto" alt="Screenshot of LiberNT" />

- https://libernt.com
- https://news.ycombinator.com/item?id=50243914

1. Convert .vhd to .qcow2:
```
qemu-img convert -f vpc -O qcow2 LiberNT.vhd LiberNT.qcow2
```
2. Create start.sh to start like ReactOS 64bit:
```
qemu-system-x86_64 -m 3G -drive if=ide,index=0,media=disk,file=LiberNT.qcow2 \
-boot order=c \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
[Qemu ReactOS 64bit](Qemu#reactos-64bit-with-networking)

## ReactOS (FOSS "Windows") achieves 3D-accelerated Half-Life on real hardware

- https://www.phoronix.com/news/ReactOS-Running-Half-Life
- https://news.ycombinator.com/item?id=48522486

## ReactOS Shows Improved Stability and 64-Bit Support at Chemnitz Linux Days 2026

- https://old.reddit.com/r/reactos/comments/1sa26yu/back_from_chemnitz_linux_days_2026/
- https://news.ycombinator.com/item?id=47613156

### Back from Chemnitz Linux Days 2026

Hello to our dear followers.

I came back from Chemnitz today and want to show you some pictures of our booth at the Linux Days 2026 and our apartment and some more stuff.

https://photos.app.goo.gl/1LrSoM4qNecdmpqh6

I will write a Blog post about it tomorrow, but here for you some first impressions.

- We showed not just the 64 Bit port running on real hardware, but also the improvements in stability.
- I had to reinstall ROS ZERO times on my devices over the two days we were there. Of course it BSODed a few times, but a simple reboot later I was able to continue.
- We had hardware accelerated GFX on two of the four notebooks we had there. Sound was active on two, too. LAN was active on ALL four of them. All with the official drivers for the devices coming from the support pages of the manufacturers.
- We showed games running this year and they ran better than I expected.
- We had quite some work to do there. I myself talked to 36 people over the two days and the others had many discussions, too. Some of these discussions were coming from very interested people with interesting questions and best wishes for our improvements and steady progress.
- Libre Office was next to us and we just HAD TO show it running on ROS. Not the newest one, but a 5.x version was running super fine.
- Catering was super good for the supporting team and all sponsors and booth maintainers :D
- The whole event is worth a visit every year. SO if you live around there, come by next year ^^ (Well, two of our booth maintainers came from USA just to help there and for the Hackfest afterwards)
- The days after CLT were used for a little Hackfest, just like we did last year. It's still up and running right now. I had to leave early due to personal reasons, but the rest still is there and hacks around.

This is it for now. More and more details will follow.

## ReactOS Starts 2026 with a Major Step Toward Windows NT6 Compatibility

- https://www.phoronix.com/news/ReactOS-Starts-2026
- https://archive.is/27hhx
- https://news.ycombinator.com/item?id=46460798
- https://archive.is/4pcXS

## ReactOS 0.4.15 Released 2025-03-21

- https://reactos.org/project-news/reactos-0415-released/
- https://news.ycombinator.com/item?id=43441051

## Screenshot

ReactOS 32bit, compiled from source at 2025-03-17, running newest Lazarus 4.0 RC2:

<img src="https://howinfo.github.io/reactos/reactos-lazarus.png" width="100%" alt="ReactOS with newest Lazarus IDE" />

## What is ReactOS ?

Website: https://reactos.org

ReactOS is original code, independently developed Windows 2003 32bit compatible OS. There is not any code that is copied from MS, MS can not shut them down.

ReactOS is Open Source. You can make your own ReactOS distro:
https://reactos.org/faq/#free-and-open-source

"The ReactOS kernel is the only complete implementation of an NT kernel outside of the Microsoft campus"
https://reactos.org/architecture/

## Download ReactOS nightly builds

At page https://reactos.org/getbuilds/ , checkmark these only, and click Search:
```
[X] Boot CDs      [ ] x86 GCC Debug
[ ] Live CDs      [X] x86 GCC Release
                  [ ] x86 MSVC Debug
                  [X] x64 MSVC Debug

[Search]
```
Then download newest ReactOS 32bit and ReactOS 64bit.

## Compatible software

ReactOS has Application Manager GUI for downloading files,
but downloading is sometimes slow, so here are some
mirrors of the ReactOS compatible software.

- Webbrowsers
  - Netsurf 3.10 http://download.netsurf-browser.org/netsurf/releases/pre-built/windows/3.10-netsurf.exe
  - Mypal, based on Firefox https://github.com/reactosapps/apps/releases/download/0.01/mypal-27.9.4.win32.installer.exe
- 2024-04-04 downloaded 8 GB of ReactOS apps:
  - Script to download all apps: https://github.com/reactosapps/apps
  - List of all apps: https://github.com/reactosapps/apps/releases/tag/0.01
- ReactOS Application Manager source code
  - Newest ReactOS App Manager:
    - https://github.com/reactos/rapps-db
    - https://reactos.org/wiki/RAPPS

## Building ReactOS from source at newest Ubuntu 24.10 amd64

```
sudo add-apt-repository ppa:reactos/rosbe-unix

sudo apt update

nano /etc/apt/sources.list.d/reactos-ubuntu-rosbe-unix-oracular.sources
```
There change
```
Suites: oracular
=>
Suites: focal
```
Then continue installing build environment:
```
sudo apt update

sudo apt -y install rosbe-unix build-essential ninja-build
```
Start RosBe and build ReactOS:
```
/usr/RosBE/RosBE.sh

mkdir -p ~/repos

cd ~/repos

git clone https://github.com/reactos/reactos

cd reactos

./configure.sh

cd output-MinGW-i386

ninja bootcd
```
This will build `bootcd.iso` to directory output-MinGW-i386, that is ReactOS 32bit install iso.

Related:

- https://reactos.org/wiki/Build_Environment
- https://launchpad.net/~reactos/+archive/ubuntu/rosbe-unix

## Download ReactOS and VirtualBox

Download ReactOS 32bit stable release bootcd from https://reactos.org

Download newest VirtualBox from https://www.virtualbox.org

## Install VirtualBox

### To Windows

1. Install exe.
2. Install Oracle VM VirtualBox Extension Pack from https://www.virtualbox.org/wiki/Downloads

### To Linux

1. Add repo for your distro.
2. Add keys for repo.
3. Install VirtualBox.
4. Install Oracle VM VirtualBox Extension Pack from https://www.virtualbox.org/wiki/Downloads
5. Add your Linux username (like /home/username directory , there is username) to group vboxusers:

```
sudo nano /etc/group
```
And there for example:
```
vboxusers:x:143:username
```
Save and exit nano: Ctrl-o Enter Ctrl-x

6. Reboot

## Install ReactOS

1. Copy reactos.iso to /home/user/VirtualBox VMs, if on Linux.

2. When you add new VM to VirtualBox starting with name "ReactOS", VirtualBox automatically selects Windows 2003 32bit, but you need to add more compatible settings from here:
https://reactos.org/wiki/VirtualBox

I used these settings with newest ReactOS:
- General: ReactOS, Windows 2003 32bit
- System/Motherboard: 4096 MB (because I'm compiling. Although 2000 GB could be enough).
- System/Motherboard: [X] Enable I/O APIC
- System/Processor: 1 CPU
- Dispay/Screen: Video Memory: 64 MB (max if installing VirtualBox client extensions, but I did not install them). VBoxVGA. No 3D Acceleration, because it's not supported in newest VirtualBox (only old VirtualBox supports it).
- Storage: 60 GB .vdi (compiling ReactOS may take 30 GB)
- Storage: Add reactos.iso to virtual CD drive from /home/username/VirtualBox VMs
- Audio: Pulseaudio (if linux)
- Network: Bridged Adapter (because I test webservers, ReactOS has it's own IP address at network)
- Network/Adapter 1/Advanced/Adapter Type: PCnet-FAST III
- USB: 2.0

3. Click OK and Start, to start ReactOS VM.

4. When installing ReactOS, and selecting filesystem, I usually select FAT32 Quick format, that is most stable. Yes, there is also Btrfs option.

5. For resolution, I selected 1024x786x32, because it fits to my laptop screen.

6. (For language, I chose my mother language, Finnish. I'm translating ReactOS to Finnish.)

There is also ReactOS 64bit, but it's not as stable as ReactOS 32bit. I don't know does 64bit version nightly images boot properly yet.

### Downloading file

Newest Nightly ReactOS 32bit https://reactos.org/getbuilds/ has "Wine Internet Explorer" icon at top right corner.
It can show webpages, but not download files, as of 2023-09-08.

For downloading files, the dwnl.exe binary in `%systemroot%\system32` will prove helpful. It should be usable from the ReactOS Command Prompt.

It's this simple: `dwnl.exe http://www.example.com/ example.htm`

This info was found from https://reactos.org/forum/viewtopic.php?p=147608#p147608

### Programming

- Lazarus 4.0 RC2
  - For ReactOS 32bit: https://download.lazarus-ide.org/Lazarus%20Windows%2032%20bits/Lazarus%204.0RC2/lazarus-4.0RC2-fpc-3.2.2-win32.exe
  - For ReactOS 64bit: https://download.lazarus-ide.org/Lazarus%20Windows%2064%20bits/Lazarus%204.0RC2/lazarus-4.0RC2-fpc-3.2.2-win64.exe

### Office

- LibreOffice
  - https://downloadarchive.documentfoundation.org/libreoffice/old/5.4.7.2/win/x86/
  - https://github.com/reactosapps/apps/releases/tag/0.01

## Install software to ReactOS

From ReactOS Desktop doubleclick `ReactOS Application Manager`, there in GUI is list  apps that are compatible with ReactOS. Not all newest software works on ReactOS. There MyPal webbrowser is most compatible with Javascript etc.

If downloading some software is slow, then it may be easier and faster to download it on Linux side, use Brasero or K3b to add those files to .iso image, and add that .iso to CD/DVD drive of VirtualBox ReactOS VM.

## Compiling newest ReactOS git version on ReactOS

Compiling ReactOS on ReactOS works, I just tried it. (Compiling ReactOS on Linux did not work on my too new distro Ubuntu 22.04).

1. Install Mypal webbrowser and Git for Windows from ReacOS App Store. That old Mypal version is fork of Firefox, made compatible with WinXP and ReactOS. Newer Mypal versions do not run in ReactOS (newest Mypal is at https://mypal-browser.org and source at https://github.com/Feodor2/mypal).

2. Use Mypal to download newest RosBe Windows version from https://reactos.org/wiki/Build_Environment (because ReactOS App Store has old version). Create directory C:\repos with ReactOS File Manager. Then install RosBe, to use C:\repos as home directory (this is because by default it would set home directory somewhere where is space in directory name, there can not be space because then it does not work).

3. Double click RosBe from desktop, or from Start menu.

4. Build info is at https://reactos.org/wiki/Building_ReactOS , but I did it like below:

```
cd C:\repos
```

5. Clore ReactOS repo:

a) Smallest download, only newest code, no version history:
```
git clone --branch master --depth 1 https://github.com/reactos/reactos
```

b) Biggest download, all history:
```
git clone https://github.com/reactos/reactos
```

6. Compile only bootcd:
```
cd reactos

configure.cmd

cd output-MinGW-i386

ninja bootcd
```

7. Using Mypal webbrowser, upload `C:\repos\reactos\output-MinGW-i386\bootcd.iso` somewhere.

8. Create new VirtualBox VM, for example named `ReactOS newest`, and install it like above at `Install ReactOS` 
