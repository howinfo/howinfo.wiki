## DOING THIS IS NOT SAFE

SpinRite expects exclusive access to disk, so it is safer to directly boot SpinRite.

Running at emulation could cause problems like corruption.

YMMV.

## SpinRite disk fixer website

At 2024-08-08, currently newest is SpinRite 6.1, released at 2024.

https://www.grc.com/spinrite.htm

## Running SpinRite at Qemu

At screenshot I'm running SpinRite at Qemu at M1 Air at Asahi Ubuntu 24.04 arm64.

SpinRite works at FreeDOS at i386 and amd64. If your CPU is not i386 or amd64, you can not directly boot from floppy/CD/USB. Instead, you can use Qemu to run SpinRite. Qemu is available for most operating systems.

<img src="https://howinfo.github.io/spinrite/spinrite.png" width="100%" alt="Running SpinRite at Qemu" />

## 1) Installing Qemu
```
sudo apt -y install qemu-system
```

## 2) From SpinRite GUI save .iso file

SpinRite.exe GUI can be run at:

- Windows
- Linux i386 and amd64:
```
sudo apt -y install wine

wine SpinRite.exe
```
- Mac:
```
brew install wine-stable

wine SpinRite.ext
```
There can be clicked button to save bootable SpinRite.iso, that uses FreeDOS.

## 3) Create Qemu start script

Change to root:
```
sudo su
```
Edit `start.sh` to have the following. If harddisk is not at /dev/sda1, change it to elsewhere.
```
qemu-system-i386 -m 400M \
-drive if=ide,index=0,media=disk,file=/dev/sda1,format=raw \
-drive if=ide,index=2,media=cdrom,file=SpinRite.iso \
-serial stdio -boot order=d
```
Change script to executeable:
```
chmod +x start.sh
```
## Unmount disk and start SpinRite as root

Unmount disk:
```
umount /dev/sda1
```
Start SpinRite:
```
./start.sh
```
