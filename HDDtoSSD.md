## Make Computer Faster: Change noisy HDD to 10x faster silent SSD

SSD is 10x faster than HDD. NVME is usually faster than SSD.

Spinning magnetic disk, can be noisy: Floppy Disk, HDD Hard Disk.

Flash Storage, is silent: USB Stick, Compact Flash, SSD, NVME.

If it is possible to add more RAM to your computer, that also helps.

[Some most used operating systems listed here](Asahi#Distros).

HDD and SSD storage size is for example 20 - 2000 GB, that is 0.02 TB - 2 TB.
Smallest SSD usually is about 100 GB.

## Disk types

Some disk types only work at some specific computers, or not all.
You can search for more info from Wikipedia, Web Search, YouTube, Google Gemini AI https://gemini.google.com , etc.

Disk | Image
------- | -------
2.5" SATA HDD | <img src="https://howinfo.github.io/disk/sata-hdd25.jpeg" width="200" height="auto" alt="Image of 2.5 SATA HDD" />
2.5" SATA SSD | <img src="https://howinfo.github.io/disk/sata-ssd25.jpeg" width="200" height="auto" alt="Image of 2.5 SATA SSD" />
2.5" IDE HDD  | <img src="https://howinfo.github.io/disk/ide-hdd25.jpeg"  width="200" height="auto" alt="Image of 2.5 IDE HDD" />
2.5" IDE SSD  | <img src="https://howinfo.github.io/disk/ide-ssd25.jpeg"  width="200" height="auto" alt="Image of 2.5 IDE SSD" />
3.5" IDE HDD, usually at Desktop computer  | <img src="https://howinfo.github.io/disk/ide-hdd35.jpeg"  width="200" height="auto" alt="Image of 3.5 IDE HDD" />
NVME | <img src="https://howinfo.github.io/disk/nvme.jpeg"  width="200" height="auto" alt="Image of NVME" />
Compact Flash | <img src="https://howinfo.github.io/disk/cf.jpeg" width="200" height="auto" alt="Image of Compact Flash" />

There are more disk types, you can search what is available and where.

## Adapter types

Adapter | Image
------- | -------
USB to SATA HDD/SSD adapter | <img src="https://howinfo.github.io/disk/usb-sata-adapter.jpeg" width="200" height="auto" alt="Image of USB to SATA adapter" />
2.5" IDE to SD adapter | <img src="https://howinfo.github.io/disk/ide25-microsd-adapter.jpeg" width="200" height="auto" alt="Image of 2.5 IDE to SD adapter" />
2.5" IDE to Compact Flash adapter | <img src="https://howinfo.github.io/disk/cf-ide25-adapter.jpg" width="200" height="auto" alt="Image of 2.5 IDE to Compact Flash adapter" />
3.5" IDE to 2.5" SATA adapter | <img src="https://howinfo.github.io/disk/ide35-sata25-adapter.jpg" width="200" height="auto" alt="Image of 3.5 IDE to 2.5 SATA adapter" />
3.5" IDE to SD adapter | <img src="https://howinfo.github.io/disk/ide35-microsd-adapter.jpg" width="200" height="auto" alt="Image of 3.5 IDE to SD adapter" />
SD to microSD adapter | <img src="https://howinfo.github.io/disk/microsd.jpeg" width="200" height="auto" alt="Image of SD to microSD adapter" />
Compact Flash to microSD adapter | <img src="https://howinfo.github.io/disk/cf-microsd.png" width="200" height="auto" alt="Image of Compact Flash to microSD adapter" />

There are more adapter types, you can search what is available and where.

## Copying bootable operating system disk to file

https://wiki.archlinux.org/title/Dd

## Copying bootable operating system disk from HDD to SSD

This copies full bootable operating system and all files, for example bootable Windows or Linux disk, all content.

1. If you are copying all from HDD to SSD, SSD needs to be bigger than HDD.

2. Look at your computer model, search from google or YouTube, how to get to BIOS/UEFI, and change to boot from USB Linux Mint stick.
   Download Linux Mint Mate and write it to USB disk with Balena Etcher https://etcher.balena.io .
   If computer does not boot from USB, you may need to disable Secure Boot at BIOS/UEFI.

3. After booting from USB Linux Mint stick, check what disk you have:

Mouted disks:
```
df -h
```
Devices:
```
ls /dev
```
Size and details of HDD or SSD:
```
fdisk -l /dev/sda

fdisk -l /dev/sdb

fdisk -l /dev/sdc
```
Size and details of NVME:
```
fdisk -l /dev/nvme1n1p1 

fdisk -l /dev/nvme1n1p2

fdisk -l /dev/nvme1n1p3
```
Size and details of microSD: 
```
fdisk -l /dev/mmcblk0

fdisk -l /dev/mmcblk1
```
4. Unmount source and destination disks:
```
sudo umount /dev/sda

sudo umount /dev/sdb
```
5. Copying all disk content to bigger disk:
```
sudo dd if=/dev/sda of=/dev/sdb bs=64M conv=sync status=progress
```
6. While copying is in progress, wite this script to textfile, and run it
   at other terminal tab or terminal window to sync write buffers to disk,
   so that copying will not slow down because of buffers full:

syncloop.sh:
```
#!/bin/bash

# Set counter
counter=1

while true
do
  echo "$counter: Syncing write buffers. Press CTRL-C to stop."
  
  # Write sync buffers to disk
  sync
  
  # Increment counter
  ((counter++))
  
  # Wait one second
  sleep 1
done
```
7. Make it executeable:
```
chmod +x syncloop.sh
```
8. Run it:
```
sudo ./syncloop.sh
```
9. After copying, stop syncing with Ctrl-C.

Test that all is synced to disk:
```
sudo sync
```
At file manager click ⏏ Eject to remove disk safely, if it is mounted.

## Copying all files recursively

This copies all files and subdirectories recursively. Also run syncloop.sh like at above.

```
sudo su

rsync -aur --progress /media/mint/sourcedir /media/mint/destinationdir

sync
```
If there is need delete files from source so that it fits to destination,
delete from source, and then sync like this to also delete from destination:
```
sudo su

rsync -aur --progress --delete /media/mint/sourcedir /media/mint/destinationdir

sync
```
## Making partitions

Linux Mint has GParted for editing disk partitions.

If it's not installed, install with:

```
sudo apt-get -y install gparted
```

It can be started from menu, or from terminal:

```
sudo gparted
```

## If Linux does not boot from disk

Write boot repair .iso to USB with Balena Etcher and boot from USB: https://sourceforge.net/projects/boot-repair-cd/

Or alternatively:

1. Check at BIOS/UEFI what disk is booting fist.

2. Boot from USB Linux Mint stick, and check are partition IDs at /etc/fstab correct.

Check what is partition id:

```
sudo blkid /dev/sda
```
Boot and swap partition IDs are defined at `/etc/fstab`
```
sudo nano /etc/fstab
```

## At Win10, check do you have HDD or SSD

1. Press Ctrl + Shift + Esc to open the Task Manager.
2. If you see a small window, click More details at the bottom.
3. Click on the Performance tab at the top.
4. On the left-hand sidebar, click on Disk (C:).
5. Look on the right side under the graph; it will explicitly state HDD or SSD next to "Type."

## GUI software for checking computer model, RAM, CPU

- Windows:
  - CPU-Z
  - https://www.cpuid.com/softwares/cpu-z.html
- Linux: 
  - `sudo apt-get -y install cpu-x`
  - https://thetumultuousunicornofdarkness.github.io/CPU-X/

## Check computer model number

a) From bottom of your laptop

b) CMD.EXE or PowerShell: `wmic csproduct get name`

## YouTube videos, how to change HDD to SSD at your computer model

Search YouTube for your specific computer model.

Usually, steps are:

1. Remove power wall cable.
2. Open bottom of computer safely, without breaking it.
2. Remove battery, so that you would not get electric shock.
2. Remove screws from bottom of your computer and HDD.
3. When computer is open, it is useful to carefully remove dust from fans etc with dust blower or vacuum cleaner.
4. Take away HDD, change to SSD.
5. Add back screws of SSD and computer, etc.

Example videos of changing HDD to SSD:

- Some Win10 laptop: https://www.youtube.com/watch?v=rw6qk_ljH-A
- HP 17.3" laptop: https://www.youtube.com/watch?v=hWq1GK-fM_A
- PPC Mac Mini: https://www.youtube.com/watch?v=PTKKWTau-Pc
