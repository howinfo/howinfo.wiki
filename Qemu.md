[iPhone](iPhone)

[Swift](Swift)

[VirtualBox](VirtualBox)

## QEMU is wasting your time

- https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time
- https://news.ycombinator.com/item?id=50867684

## Show HN: RK3588 QEMU emulator running unmodified Armbian images

- https://github.com/petabyt/clanker-rkqemu
- https://news.ycombinator.com/item?id=50685105

## Cuttlefish on Mac: Android's Virtual Device Framework on Apple Silicon

- https://engineering.fb.com/2026/11/13/android/cuttlefish-on-mac/
- https://news.ycombinator.com/item?id=50510385

## Emulating an iPhone in QEMU

- https://eshard.com/posts/emulating-ios-14-with-qemu
- https://news.ycombinator.com/item?id=43592409

## iPhone 11 emulation done in QEMU

- https://github.com/ChefKissInc/QEMUAppleSilicon
- https://news.ycombinator.com/item?id=44258670

## A minimal kernel in Swift, running in QEMU

- https://carette.xyz/posts/minimal_swift_kernel_on_qemu/
- https://news.ycombinator.com/item?id=49977351

## Running Windows 11 and Server 2025 with macOS Virtualization.framework

- https://mustafaakin.dev/blog/windows-on-tart/
- https://news.ycombinator.com/item?id=49920173

## Triton: DirectX 11 Driver for QEMU

- https://blog.getutm.app/2026/introducing-triton-directx-11-driver-for-qemu/
- https://news.ycombinator.com/item?id=49221711

## Unicorn – The Ultimate CPU Emulator

- Based on Qemu
- https://www.unicorn-engine.org
- https://news.ycombinator.com/item?id=48553450

## Big-Endian Testing with QEMU

- https://www.hanshq.net/big-endian-qemu.html
- https://news.ycombinator.com/item?id=47626462

## Quickemu: Quickly create and run optimised Windows, macOS and Linux VMs

- https://github.com/quickemu-project/quickemu
- https://news.ycombinator.com/item?id=46430815

## Run anciet Unix

- https://github.com/felipenlunkes/run-ancient-unix

## Blockdiff: We built our own file format for VM disk snapshots

- https://cognition.ai/blog/blockdiff
- https://archive.is/PAqq5
- https://news.ycombinator.com/item?id=45433926
- https://archive.is/430rj

## Define policy forbidding use of AI code generators

- https://github.com/qemu/qemu/commit/3d40db0efc22520fa6c399cf73960dced423b048
- https://news.ycombinator.com/item?id=44382752

## TCP/IP on Windows for Workgroups 3.11 in 2025 under QEMU

- https://www.uninformativ.de/blog/postings/2025-05-25/0/POSTING-en.html
- https://news.ycombinator.com/item?id=44088806

## Parallels can run x86 versions of Windows or Linux on Apple Silicon

- https://arstechnica.com/gadgets/2025/01/parallels-desktop-gains-really-slow-support-for-x86-oses-on-apple-silicon/
- https://news.ycombinator.com/item?id=42750655

## VMware Fusion and Workstation Are Now Free for All Users

- https://blogs.vmware.com/cloud-foundation/2024/11/11/vmware-fusion-and-workstation-are-now-free-for-all-users/
- https://news.ycombinator.com/item?id=42111314
- https://github.com/howinfo/howinfo/wiki/VMware

## Smashing the Limits: Installing Windows XP in DOSBox-X (2023)

- https://fabulous.systems/posts/2023/07/installing-windows-xp-in-dosbox-x/
- https://news.ycombinator.com/item?id=42008499

## Win11 bare metal to Qemu

Note: Qemu is available for many CPU/OS.

1. Download SysInternals SDelete and run at Win11 cmd.exe as Administrator: `sdelete -z C:` . If there is more partitions, then also for those: `sdelete -z D:` . This will make .qcow2 disk image smaller, because free disk space is not included.
2. Add external harddrive that has enough disk space.
3. Start computer from Linux USB (like Linux Mint or Ubuntu)
4. When Windows is `/dev/sda` (or `/dev/nvme1n1` NVME disk, or `mmcblk0 eMMC disk), and external disk is `/dev/sdb`, at terminal change to root, unmount partitions like `/dev/sda1` (or `/dev/nvme1n1p1` and `/dev/nvme1n1p2` NVME disk, or `mmcblk0p1` and `mmcblk0p2 eMMC disk) , if they are mounted. 
```
sudo su

df -h

umount /dev/sda1

umount /dev/sda2
```
5. Mount `/dev/sdb1` by clicling partition at it, or at Terminal:
```
mount /dev/sdb1 /mnt
```
6. Install qemu-utils and qemu-system
```
apt update

apt -y install qemu-utils qemu-system
```
7. Copy Windows harddrive to `.qcow2` file to external disk. Sync command will write content of disk buffers to disk.
```
qemu-img convert -f raw -O qcow2 /dev/sda /mnt/win11.qcow2

sync

cd /mnt

nano start.sh
```
8. To `start.sh`, copy paste this text. `-m 4G` is amount of RAM used for Win11, adjust it to 8G if you have 16 GB RAM or more. Win11 likes to have more RAM.
```
qemu-system-x86_64 -hda win11.qcow2 -cdrom win11.iso -boot c \
-smp 2 -m 4G -usbdevice tablet \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
9. Save and Exit nano: Ctrl-o Enter Ctrl-x
10. Make start.sh executeable:
```
chmod +x start.sh
```
11. Try to start Win11 in Qemu. With changed hardware, there could be blue screens (reboot or safe more or restoring to original configuration could help), or problems with Windows activation (try to activate, click hardware changed recently, select from list of PCs you used recently which one to activate). If activation works, make backup of that `win11.qcow2` image, because sometimes activating Windows again does not work. 
```
./start.sh
```
12. After testing, unmount disks:
```
cd /

umount /mnt
```

More info at: https://github.com/howinfo/howinfo/wiki/Qemu#win11-x86_64-with-networking

## How to create a Windows 11 VM at Asahi Fedora Remix

From: https://github.com/AsahiLinux/docs/pull/206/files

#### Introduction
Here's a simple guide to install Windows 11 on Fedora Asahi Remix!
This is going over how to install, configure, and manage your own instance of Windows 11 if you ever need anything from windows besides having to switch hardware or use bare metal windows machines. 
Credits to: aykevl and Davide Calvaca

#### Steps
1. Install QEMU, via the command `dnf install qemu` or if you want a more generalized install, do `dnf install @virtualization` which installs all the necessary requirements to have a virtual machine setup but that is out of scope for this guide. 
2. Create a new directory on your desktop or wherever, naming it to whatever you want, i.e. let's say, `windows11` using `mkdir windows11 via an appropriate terminal application or right clicking and making a directory on your desktop. 
3. Go into that directory with `cd windows11` 
4. Download a Windows 11 ISO, appropriately the Windows 11 IoT build for ARM64 [here](https://www.microsoft.com/en-us/evalcenter/download-windows-11-iot-enterprise-ltsc-eval). Feel free to rename it to a good name like `windows-11.iso` using `mv` in your appropriate terminal application of choice.
5. Along with that ISO, it would be good to use the virtio-drivers to better improve performance of the machine. Feel free to download it [here](https://github.com/virtio-win/kvm-guest-drivers-windows/wiki/Driver-installation) and renaming it appropriately to `win11-virtio.iso`.
6. Create a virtual disk for your Windows 11 VM by using the command: `qemu-img create -f qcow2 win11.qcow2 25G` and adjusting it to how much disk space you would want, 25GB is a placeholder. 
7. Here we are going to create a startup script for our Windows 11 VM. Create a file named `win11.sh` and make sure it is executable with `chmod +x win11.sh`. The contents should be:
``` {.md .copy}
 #!/bin/sh
performance_cores=$(awk '
  /^processor/ { proc=$3 } 
  /^CPU part/ {
    if ($4 == "0x023" || $4 == "0x025" || $4 == "0x029" || $4 == "0x033" || $4 == "0x035" || $4 == "0x039")
      procs=procs ? procs","proc : proc
  } END { print procs }
' /proc/cpuinfo)
taskset -c "$performance_cores" \
  qemu-system-aarch64 \
    -display sdl,gl=on \
    -cpu host \
    -M virt \
    -enable-kvm \
    -m 2G \
    -smp 2 \
    -bios /usr/share/edk2/aarch64/QEMU_EFI.fd \
    -hda win11.qcow2 \
    -device qemu-xhci \
    -device ramfb \
    -device usb-storage,drive=install \
    -drive if=none,id=install,format=raw,media=cdrom,file=windows-11-iot.iso \
    -device usb-storage,drive=virtio-drivers \
    -drive if=none,id=virtio-drivers,format=raw,media=cdrom,file=virtio-win.iso \
    -object rng-random,filename=/dev/urandom,id=rng0 \
    -device virtio-rng-pci,rng=rng0 \
    -audio driver=pipewire,model=virtio \
    -device usb-kbd \
    -device usb-tablet \
    -nic user,model=virtio-net-pci
```
!!! note
    You may have to adjust the file arguments if you have named it something different than windows-11-iot.iso and virtio-win.iso 

8. Now run `./win11.sh`. A QEMU window pops up. After going through some boot screens, it should show “Press any key to boot from CD or DVD…”. Press any key to boot Windows (quickly, because otherwise you’ll end up in a UEFI console).
9. Windows should now be booting, and you should end up in the Windows 11 setup. Most of this is straightforward, but there is one thing to be aware of:
In the “Select location to install Windows 11”, no drives are shown. Fix this by clicking “Load Driver”, “Browse”, expand the virtio-win drive, and select viostor → w11 → ARM64. Click OK. Select the “Red Hat VirtIO SCSI controller” that appears, and click install.
10. During the installation, the VM will reboot a few times. Don’t do anything, just let it happen.
11. After installation you’ll end up in the first boot wizard (to configure location, keyboard, etc).
In the “Let’s connect you to a network”, click “Install driver”, open the virtio-win drive, navigate to NetKVM → w11 → ARM64, and click “Select folder”. Wait a few seconds, and the network adapter should appear. You can now continue.
12. After completing the installation, you should have a working Windows 11 install!

#### Post Installation
Shut down the VM as usual to not make Windows scared (don’t just exit the win11.sh script). To boot it again, simply run the ./win11.sh script again.

After installation, you can remove the two ISOs and remove the following 4 lines from the win11.sh script:
``` md
-device usb-storage,drive=install \
    -drive if=none,id=install,format=raw,media=cdrom,file=windows-11-iot.iso \
    -device usb-storage,drive=virtio-drivers \
    -drive if=none,id=virtio-drivers,format=raw,media=cdrom,file=virtio-win.iso \
```

### SSH Steps
1. Modify the QEMU command line, replace `-nic user,model=virtio-net-pci` with `-device virtio-net-pci,netdev=net0 -netdev user,id=net0,hostfwd=tcp::5555-:22` to forward port 5555 to port 22 in the VM (you can pick another port if you like).
2. Start “Optional Features”, click “View features”, search for OpenSSH Server, and install it. (This takes a while).
3. Allow port 22 through the Windows firewall, see [this StackOverflow post](https://stackoverflow.com/questions/68594235/allow-ssh-protocol-through-win-10-firewall).
4. Start “Services”, look for “OpenSSH SSH Server”, and start it (right click → start). Also, right click on it, go to properties, and set the startup type to automatic so it always starts at boot.
5. Now you can SSH into your Windows system using ssh yourusername@localhost -p 5555!
6. If you want to log into the system using public-key authentication, you can put the public key in C:\ProgramData\ssh\administrators_authorized_keys (assuming your account is an administrator account).

## More disk space to UTM Debian 12 Rosetta image

1. `softwareupdate --install-rosetta --agree-to-license`
2. With rosetta, it's possible to install amd64 software: `sudo apt install wine:amd64 snapd:amd64`
3. `brew install qemu`
4. Move .utm file to Documents and rename to Deb12.utm
5. Duplicate Deb12.utm at macOS Finder, to have backup.
6. At Debian, clean disk size to be able to make size smaller better with `sudo fstrim -av` (or as root `dd if=/dev/zero of=/mytempfile && rm /mytempfile`)
7. `cd Deb12.utm/Data`
8. Compress .img file. Change 12345.img in that command to actual filename of .img file in that directory: `qemu-img convert -f raw -O qcow2 -c 12345.img deb.qcow2`
9. Add more disk space: `qemu-img resize deb.qcow2 +300G`
10. Download most downloaded UPupBB .iso from https://sourceforge.net/projects/pb-gh-releases/files/NoblePup32_release/
11. Create `start.sh` with this content and make it executeable with `chmod +x start.sh` and start it with `./start.sh` to start Puppy Linux to use GParted for resizing partitions:
```
qemu-system-i386 -m 2G -drive if=ide,index=0,media=disk,file=deb.qcow2 \
-drive if=ide,index=2,media=cdrom,file=NoblePup32-24.04-240810.iso -boot order=d \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
12. With Menu/System/Gparted, edit `/dev/sda`, click Fix button, right click swap partition and swapoff, delete swap partition, enlarge linux partition to have before it 0, and after it 1001 MB. Then create primary swap partition with name and label swap. Close GParted. click sda2 drive to open it. Run terminal command `blkid` and copy new UUID of swap partition with text editor (at top of screen menu icons, text editor) to /dev/sda2/etc/fstab, so that correct swap partition will be mounted. Close text editor and terminal. Right click sda2 and unmount it. Shutdown Puppy Linux.
13. Convert qcow2 image to raw, because UTM uses raw images: `qemu-img convert -f qcow2 -O raw deb.qcow2 deb.raw`
14. Replace original .img with deb.raw, use `ls` command to see correct filename, change it to this command to replace 12345.img filename: `mv deb.raw 12345.img`

## See what network card you have at Linux

For example, with Puppy Linux:

At terminal:
```
sudo lspci | more

sudo lsusb | more
```

And install correct network drivers, if they are not yet included.

## Qemu image directly to disk

- Install Qemu utils, that can convert qcow2, vmdk, vdi, etc
- pv shows progress of writing image
```
sudo apt -y install libnbd-bin pv qemu-tools qemu-utils
```
Change /dev/sdb to your disk you use. Unmount partitions before writing, if some is mounted, like below:
```
df -h

sudo umount /dev/sdb1 /dev/sdb2
```
As root, write image directly from qcow2 to disk `/dev/sdb` . CHANGE TO CORRECT DEVICE ! This shows progress of writing with command pv.
```
sudo su

nbdcopy -- [ qemu-nbd -f qcow2 image.qcow2 ] - | pv > /dev/sdb 
```
If you like to test command progress without writing to disk, you could write to /dev/null:
```
nbdcopy -- [ qemu-nbd -f qcow2 image.qcow2 ] - | pv > /dev/null
```
Then boot from that hard disk. If it's not only hard disk, use keys like Esc, F1, F2, F8, F12 to get booted from correct disk.

## From CD or DVD to .iso image

Usually CD or DVD is /dev/CDROM or /dev/sr0 .
```
sudo dd if=/dev/sr0 of=winxp.iso bs=20M conv=sync status=progress

sudo sync
```

## Qemu image to RAW

```
sudo apt install qemu-utils

qemu-img convert -f qcow2 -O raw image.qcow2 image.raw
```

## Raw image to disk /dev/sdb

Usually CD or DVD drive is /dev/CDROM or /dev/sr0 .
```
sudo dd if=image.qcow2 of=/dev/sdb bs=20M conv=sync status=progress
```

## SW:Ubuntu Asahi Qemu

Tested on Ubuntu 23.10 Asahi on M1 Air.

Other Ubuntu Asahi install info at https://github.com/AsahiLinux/docs/wiki/SW%3AAlternative-Distros

Also installs virt-manager.

Slirp included when compiling, to have user networking:
https://bugs.launchpad.net/qemu/+bug/1917161

```
# Debian: (libjpeg8-dev => libjpeg64-turbo-dev)
sudo apt -y install git libglib2.0-dev libfdt-dev \
libpixman-1-dev zlib1g-dev ninja-build \
git-email libaio-dev libbluetooth-dev \
libcapstone-dev libbrlapi-dev libbz2-dev \
libcap-ng-dev libcurl4-gnutls-dev libgtk-3-dev \
libibverbs-dev libjpeg8-dev libncurses5-dev \
libnuma-dev librbd-dev librdmacm-dev \
libsasl2-dev libsdl2-dev libseccomp-dev \
libsnappy-dev libssh-dev \
libvde-dev libvdeplug-dev libvte-2.91-dev \
libxen-dev liblzo2-dev valgrind xfslibs-dev \
libnfs-dev libiscsi-dev flex bison meson \
qemu-utils virt-manager python3-venv

# Ubuntu:
sudo apt -y install git libglib2.0-dev libfdt-dev \
libpixman-1-dev zlib1g-dev ninja-build \
git-email libaio-dev libbluetooth-dev \
libcapstone-dev libbrlapi-dev libbz2-dev \
libcap-ng-dev libcurl4-gnutls-dev libgtk-3-dev \
libibverbs-dev libjpeg8-dev libncurses5-dev \
libnuma-dev librbd-dev librdmacm-dev \
libsasl2-dev libsdl2-dev libseccomp-dev \
libsnappy-dev libssh-dev \
libvde-dev libvdeplug-dev libvte-2.91-dev \
libxen-dev liblzo2-dev valgrind xfslibs-dev \
libnfs-dev libiscsi-dev flex bison meson \
qemu-utils virt-manager python3-venv

git clone --branch master --depth 1 https://gitlab.com/qemu-project/qemu.git

cd qemu

git submodule init

git submodule update

git clone --branch master --depth 1 https://gitlab.freedesktop.org/slirp/libslirp

cd libslirp

meson build

ninja -C build install

cd ..

mkdir build

cd build

../configure --enable-slirp

make -j$(nproc)

sudo make install
```
## Qemu GUI

https://gitlab.com/qtemu/gui

https://archhurd.org

<img src="https://howinfo.github.io/qtemu/qtemu.png" width="100%" alt="QtEmu" />


## Amiga C  compiler workaroud

At Asahi Fedora arm64 at M1 Air happens this error, when running      
Amiga C compiler with qemu-user for i386,
when using https://github.com/xet7/darkesthour  

```
$ qemu-i386 /opt/m68k-amigaos/bin/m68k-amigaos-gcc
qemu-i386: /opt/m68k-amigaos/bin/m68k-amigaos-gcc: Unable to find a guest_base
  to satisfy all guest address mapping requirements
  00000000-ffffffff
```
This is bug that happens at Fedora: https://gitlab.com/qemu-project/qemu/-/issues/2082

There is workaroud at `.spec` file:
```
--enable-pie
```
It works around the issue by making the qemu binary load address random,
o the issue now happens sometimes, while it looks like it is solved.

## Networking examples for various OS

https://wiki.qemu.org/Documentation/Networking

## ReactOS x86 32bit with networking

https://reactos.org

```
wget reactos-32bit-bootcd-nightly.7z

7z x reactos-32bit-bootcd-nightly.7z

mv reactos*.iso ReactOS.iso
```
20G is max growable disk size here:
```
qemu-img create -f qcow2 ReactOS32.qcow2 20G
```
Here `-m 3G` is 3 GB RAM.

Edit `start32.sh` and set it executeable `chmod +x start32.sh` with this content:
```
qemu-system-i386 -m 3G -drive if=ide,index=0,media=disk,file=ReactOS32.qcow2 \
-drive if=ide,index=2,media=cdrom,file=ReactOS32.iso -boot order=d \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
Then run `./start32.sh`

## ReactOS 64bit with networking

20G is max growable disk size here:
```
qemu-img create -f qcow2 ReactOS64.qcow2 20G
```
Here `-m 3G` is 3 GB RAM.

Edit `start64.sh` and set it executeable `chmod +x start64.sh` with this content:
```
qemu-system-x86_64 -m 3G -drive if=ide,index=0,media=disk,file=ReactOS64.qcow2 \
-drive if=ide,index=2,media=cdrom,file=ReactOS64.iso -boot order=d \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```

<img src="https://howinfo.github.io/reactos/reactos64blender.png" width="100%" alt="ReactOS 64bit Blender" />

## WinXP x86 32bit with networking

1) Create growable harddisk image of 80 GB:
```
qemu-img create -f qcow2 winxp.qcow2 80G
```
2) Start install from winxp.iso

Edit `start.sh` and set it executeable `chmod +x start.sh`, here `-m 4G` is 4 GB RAM:
```
qemu-system-i386 -m 4G -drive if=ide,index=0,media=disk,file=winxp.qcow2 \
-drive if=ide,index=2,media=cdrom,file=winxp.iso -boot order=d \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
3) After install, boot without iso
```
qemu-system-i386 -m 4G -drive if=ide,index=0,media=disk,file=winxp.qcow2 \
-boot order=c \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```

## Win10 x86_64 with networking

1) Create growable harddisk image of 80 GB:
```
qemu-img create -f qcow2 win10.qcow2 80G
```
2) Start install from win10.iso

Edit `start.sh` and set it executeable `chmod +x start.sh`, here `-m 4G` is 4 GB RAM:
```
qemu-system-x86_64 -m 4G -drive if=ide,index=0,media=disk,file=win10.qcow2 \
-drive if=ide,index=2,media=cdrom,file=win10.iso -boot order=d \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
3) After install, boot without iso
```
qemu-system-x86_64 -m 4G -drive if=ide,index=0,media=disk,file=win10.qcow2 \
-boot order=c \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```

## Win11 x86_64 with networking

1) Create growable harddisk image of 80 GB:
```
qemu-img create -f qcow2 win11.qcow2 80G
```
2) Start install from win11.iso

Edit `start.sh` and set it executeable `chmod +x start.sh`, here `-m 4G` is 4 GB RAM, `-usbdevice tablet` makes using mouse more exact:
```
qemu-system-x86_64 -hda win11.qcow2 -cdrom win11.iso -boot d \
-smp 2 -m 4G -usbdevice tablet \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```

3) When installing Win11

a) Use bypass registry keys:

https://blogs.oracle.com/virtualization/post/install-microsoft-windows-11-on-virtualbox

b) Figure out UEFI and TPM and how to activate it, not tested:

- https://getlabsdone.com/how-to-install-windows-11-on-kvm/
- https://getlabsdone.com/how-to-enable-tpm-and-secure-boot-on-kvm/
- https://github.com/stefanberger/swtpm/wiki
- https://www.reddit.com/r/AsahiLinux/comments/y7hplo/virtual_machines_on_asahi_linux/
- https://that.guru/blog/uefi-secure-boot-in-libvirt/
- https://www.reddit.com/r/AsahiLinux/comments/107m4nb/windows_vm_on_asahi_qemukvm_virtmanager/

```
sudo apt-get install dh-autoreconf libssl-dev \
     libtasn1-6-dev pkg-config libtpms-dev \
     net-tools iproute2 libjson-glib-dev \
     libgnutls28-dev expect gawk socat \
     libseccomp-dev make -y

git clone https://github.com/stefanberger/swtpm

cd swtpm

./autogen.sh --with-openssl --prefix=/usr

make -j4

make -j4 check

sudo make install
```

3) After install, boot without iso
```
qemu-system-x86_64 -hda win11.qcow2 -boot c \
-smp 2 -m 8G -usbdevice tablet \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```

## Ubuntu x86_64 with networking

1) Create growable harddisk image of 80 GB:
```
qemu-img create -f qcow2 ubuntu.qcow2 80G
```
2) Start install from ubuntu.iso

Edit `start.sh` and set it executeable `chmod +x start.sh`, here `-m 4G` is 4 GB RAM:
```
qemu-system-x86_64 -m 4G -drive if=ide,index=0,media=disk,file=ubuntu.qcow2 \
-drive if=ide,index=2,media=cdrom,file=ubuntu.iso -boot order=d \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
3) After install, boot without iso
```
qemu-system-x86_64 -m 4G -drive if=ide,index=0,media=disk,file=ubuntu.qcow2 \
-boot order=c \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```

## Haiku with networking

Check supported hardware https://dev.haiku-os.org/wiki/HardwareInfo

RI Beta 5 download: https://www.haiku-os.org/get-haiku/r1beta5/

Nightly download: https://download.haiku-os.org/nightly-images/

### Haiku 64bit

Create Haiku64.qcow2 growable hard disk image of 20 GB in size:
```
qemu-img create -f qcow2 Haiku64.qcow2 20G
```
install64.sh:
```
qemu-system-x86_64 -cdrom haiku64.iso -vga std \
-hda Haiku64.qcow2 -smp 2 -boot d -m 4096 \
-net nic,model=rtl8139 -net user
```
start64.sh:
```
qemu-system-x86_64 -vga std \
-hda Haiku64.qcow2 -smp 2 -boot c -m 4096 \
-net nic,model=rtl8139 -net user
```

### Haiku 32bit

Create Haiku64.qcow2 growable hard disk image of 20 GB in size:
```
qemu-img create -f qcow2 Haiku32.qcow2 20G
```
install32.sh:
```
qemu-system-i386 -cdrom haiku32.iso -vga std \
-hda Haiku32.qcow2 -smp 2 -boot d -m 4096 \
-net nic,model=rtl8139 -net user
```
start32.sh:
```
qemu-system-i386 -vga std \
-hda Haiku32.qcow2 -smp 2 -boot c -m 4096 \
-net nic,model=rtl8139 -net user
```

### Haiku 64bit with KVM virt-install

OS variants: `virt-install --os-variant list | grep haiku`

```
sudo virt-install -r 4000 -n haiku32 --os-variant haikunightly \
--disk /data/VMs/Haiku64.qcow2,device=disk,format=qcow2 \
-c /data/VMs/Haiku/haiku64.iso \
--vcpus=4 --vnc --noautoconsole
```

## AROS

AROS 32bit with networking.

```
sudo apt update
sudo apt install qemu-system-x86 qemu-system-arm libslirp0
```

Download:

a) ArosOne 32bit .iso from https://sites.google.com/view/arosone

b) Icaros .iso from http://vmwaros.blogspot.com

At Linux Mint or Ubuntu, you can right click mount .iso image, and read manuals from `AROS Live CD / Storage / Icaros Manuals`

Create icaros.qcow2 growable hard disk image of 20 GB in size:
```
qemu-img create -f qcow2 icaros.qcow2 20G
```
At installer, install all files to same Workbench partition. Do not create separate Work partition.

At GRUB style menu, select Advanced/800x600 resolution or bigger.

install32.sh:
```
qemu-system-i386 -m 3G -drive if=ide,index=0,media=disk,file=icaros.qcow2 \
-drive if=ide,index=2,media=cdrom,file=icaros-pc-i386.iso -boot order=d \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
start32.sh:
```
qemu-system-i386 -m 3G -drive if=ide,index=0,media=disk,file=icaros.qcow2 \
-boot order=c \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
For Internet access, click:
1. AROS
2. Prefs
3. Network
4. .device listed
5. Edit
6. Device dropdown menu
7. From DEVS:networks, select `rtl8139.device`
8. Save and reboot AROS from Start menu.
9. Use OWB to browse webpages at Internet. Please wait patiently when OWB starts the first time making fonts related setup, it takes a long time. After that first time, next times OWB will start instantly.

<img src="https://howinfo.github.io/aros/aros-qemu-internet.png" width="100%" alt="Icaros network" />

Also, see Docs, click:
1. AROS
2. Storage
3. Icaros Manuals

ArosOne at VirtualBox:
- Operating System: Other/Unknown (Newest ArosOne 32bit iso install)
- 20 GB disk
- Network adapter: Intel PRO/1000 MT Desktop (NAT)
- Video Memory: 33 MB
- RAM: 3096 MB
- Resolution at Grub menu: 1024x786, with VirtualBox
- Workbench / AROS / Prefs / Network Preferences:
  - Name: net0, Device: e1000.device

## Emulating PPC64 inside Docker

https://blog.michael.kuron-germany.de/2023/06/emulating-ppc64-inside-docker/
