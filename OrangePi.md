## OrangePi 6 Plus Review

- https://boilingsteam.com/orange-pi-6-plus-review/
- https://archive.is/nXW05
- https://news.ycombinator.com/item?id=46401499
- https://archive.is/RpN9M

## OrangePi Equips Board with RISC-V Processor, 4x RJ45 Ports, and OpenWRT Support

- https://linuxgizmos.com/orangepi-equips-gateway-board-with-risc-v-processor-four-rj45-ports-and-openwrt-support/
- https://news.ycombinator.com/item?id=44285463

## Armbian Updates: OMV support, boot improvents, Rockchip optimizations

- https://www.armbian.com/newsflash/armbian-updates-nas-support-lands-boot-systems-improve-and-rockchip-optimizations-arrive/
- https://news.ycombinator.com/item?id=43960577

## OrangePi 5 with 16 GB RAM

<img src="https://howinfo.github.io/OrangePi/orangepi-nvme.jpg" width="60%" alt="OrangePi 5" />

- Top: 128 GB microSD card. Not in use after setup, booted from full sized 1 TB Samsung 980 NVME that half visible at right.
- At left, starting from top:
  - USB-C to power. Currently using power supply of M1 Air.
  - Full size HDMI to 4k LED TV at resolution 3840x2160 60Hz. Max 4096x2160.
  - USB-C to 4x USB3 Hub, those have dongles for wireless keyboard, mouse and headset.
  - Bottom: Ethernet
- 3 passive cooling added. But because when compiling with all 8 cores, temperature rises from 60 C to 83.2 C, maybe looking at additional cooling. But after compiling, CPU temperature lowers back to 62 C.

## Ubuntu 24.04 at OrangePi 5

<img src="https://howinfo.github.io/OrangePi/orangepi-ubuntu2404.png" width="100%" height="auto" alt="OrangePi Ubuntu 24.04" />

Burned out: Rockchip's best Linux distro goes AWOL

- 2024-11-12: https://www.youtube.com/watch?v=4aaF2HgTVe8

Downloads:

- https://joshua-riek.github.io/ubuntu-rockchip-download/
- https://github.com/Joshua-Riek/ubuntu-rockchip/releases
- https://github.com/Joshua-Riek/ubuntu-rockchip/wiki/Ubuntu-24.04-LTS
- http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/service-and-support/Orange-pi-5.html

## OrangePi 5 Plus

https://taoofmac.com/space/blog/2024/01/20/1800

https://news.ycombinator.com/item?id=39070730

***

Related config pages:

- https://jamesachambers.com/orange-pi-5-ssd-boot-guide/
- https://www.reddit.com/r/OrangePI/comments/10838lw/booting_orange_pi_5_from_nvme_ssd/?rdt=41289

Hardware:
- After this OrangePi 5, there is also newer Plus model: http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-5-plus.html

Distro:
- Using Armbian Jammy XFCE https://www.armbian.com/orangepi-5/

## Screenshot

<img src="https://howinfo.github.io/OrangePi/orangepi-armbian-screenshot.png" width="100%" alt="OrangePi 5" />

## Boot from NVME

### a) Armbian

https://www.armbian.com/orangepi-5/

#### 1. Update
```
sudo apt update && sudo apt full-upgrade
```

#### 2. Bootloader

```
sudo armbian-config
```
Update firmware etc. Maybe also language, keyboard and timezone.

Then: System / Install / Install/Update the bootloader on MTD Flash

#### 3. Copy microSD Card to NVME and fsck

```
sudo su

dd if=/dev/mmcblk1 of=/dev/nvme0n1 bs=20M conv=sync status=progress

sync

fsck -yf /dev/nvme0n1p2
```

#### 4. Change UUID of microSD Card or NVME

Point is:
- UUIDs should be different for microSD Card and NVME
- If booting from microSD, `/etc/fstab` at `/dev/mmc..` should have UUIDs of microSD partitions
- If booting from NVME, `/etc/fstab` at `/dev/nvme...` should have UUIDs of NVME partitions
- Because at above step you installed bootloader to MTD Flash, that is internal non-removeable storage,
you do not need microSD card when booting from NVME.
- If you don't have correct UUIDs when booting, in emergency mode you can copy UUIDs to `/etc/fstab` this way, and edit those UUIDs to be at top 2 lines of `/etc/fstab` 3 lines. Then reboot.
```
sudo blkid >> /etc/fstab
sudo nano /etc/fstab
```

Check current UUID:
``` 
sudo blkid
```
Changing microSD card UUID:
```
sudo tune2fs -U random /dev/mmcblk1p2
# or:
sudo tune2fs -O metadata_csum_seed -U random /dev/mmcblk1p2
```
Changing SSD UUID:
```
sudo apt install mtools -y

sudo mlabel -N aaaa1111 -i /dev/nvme0n1p1 ::
```
#### 5. Shutdown, remove power cable and remove microSD Card
```
sudo shutdown -h now
```
#### 6. Power on

#### 7. Resize partition

Resize NVME partition after boot:
```
sudo /usr/lib/armbian/armbian-resize-filesystem start
```

#### 8. Install GPU drivers

Some GPU drivers ppa for Armbian Jammy XFCE from https://www.armbian.com/orangepi-5/

After installing GPU drivers, at Chromium `chrome://gpu` , these results:

https://howinfo.github.io/OrangePi/Chromium-GPU-Internals.html

#### Benchmark

Samsung 980 NVME 1 TB

Running benchmark:
```
sudo curl https://raw.githubusercontent.com/TheRemote/PiBenchmarks/master/Storage.sh | sudo bash
```
Results:
```
2023-08-28 at 6:50 EET
Description: Samsung 980 NVME on Orange Pi 5                       
Alias: xet7
Result submitted successfully and will appear live on
https://pibenchmarks.com within a couple of minutes.

     Category                  Test                      Result     
HDParm                    Disk Read                 372.15 MB/s              
HDParm                    Cached Disk Read          365.58 MB/s              
DD                        Disk Write                234 MB/s                 
FIO                       4k random read            86413 IOPS (345654 KB/s) 
FIO                       4k random write           45714 IOPS (182857 KB/s) 
IOZone                    4k read                   151482 KB/s              
IOZone                    4k write                  116851 KB/s              
IOZone                    4k random read            42465 KB/s               
IOZone                    4k random write           74497 KB/s               

                          Score: 22255
```


***


### b) OrangePi manufacturer distro
```
sudo orangepi-config
```
System / Install/ Update the bootloader on SPI Flash

Resize NVME partition after boot:
```
sudo /usr/lib/orangepi/orangepi-resize-filesystem start
```

