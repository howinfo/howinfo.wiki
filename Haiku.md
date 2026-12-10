## Website

- https://www.haiku-os.org
- [RenkuOS](RenkuOS) is fork of Haiku OS
- [Olo](Olo) – A whole desktop for Linux, in the spirit of BeOS 

## Haiku R1/beta6 has been released

- https://www.haiku-os.org/news/2026-08-26_haiku_r1_beta6
- https://news.ycombinator.com/item?id=49499867

## BeBox is a Haiku application that emulates Be Inc.'s BeBox

- https://github.com/johnrash/bebox
- https://news.ycombinator.com/item?id=50111742

## Half-Life 2 running natively on HaikuOS

- https://discuss.haiku-os.org/t/haiku-nvidia-porting-nvidia-driver-for-turing-gpus/16520?page=18
- https://news.ycombinator.com/item?id=49034868

## Cosmoe: BeOS Class Library on Top of Wayland

- https://cosmoe.org
- https://news.ycombinator.com/item?id=44335907

## Calling all Haiku OS Fans (and anyone else who has heard of BeOS/Haiku)

For the last couple of days, I've been posting articles from Australian MacUser magazine about the purchase of NeXT and how the new software should be integrated. The same issue also took a look at BeOS with the idea that if the new version of Mac OS was a steaming pile of dog :poop: , then PowerPC users could switch to BeOS. Enjoy.

https://gitpi.us/article-archive/plan-be/

https://lunduke.locals.com/post/6752187/calling-all-haiku-os-fans-and-anyone-else-who-has-heard-of-beos-haiku-for-the-last-couple-of-da

## Blink Redbean

Using Blink amd64 emulator to run Redbean and other Cosmopolitan executeables at Haiku (or other OS/CPU)

https://redbean.dev

https://github.com/jart/cosmopolitan

https://github.com/jart/blink

When there is ./configure popup for debugging timer, select stop to stop it.
```
mkdir repos

cd repos

git clone https://github.com/jart/blink

cd blink

./configure

make
```
Check what paths there are:
```
echo $PATH
```
Then copy blink to path like this:
```
cp o/blink/blink /boot/system/non-packaged/bin/
```
Then at any directory, run redbean and other cosmopolitan executeables:
```
blink redbean.com
```

Related, Nim with Cosmopolitan: https://github.com/SerJaimeLannister/Cosmocc-nim

## Firefox

https://discuss.haiku-os.org/t/progress-on-porting-firefox/13493/143

https://news.ycombinator.com/item?id=41214762

## Bare metal

HP EliteBook 8460p laptop with 8 GB RAM, boot at bare metal. No Qemu.

Triple boot:
- Haiku
- Win11 (installed with Rufus)
- Ubuntu 24.04

At Haiku, internal display works. DVI to HDMI external display only works at Win11 and Ubuntu. I'll try does something work at VGA port.

https://lunduke.locals.com/newsfeed?search=EliteBook

https://lunduke.locals.com/newsfeed?search=Haiku

Showing some hardware details: https://discuss.haiku-os.org/t/your-haiku-hardware/13317

## Qemu

https://github.com/howinfo/howinfo/wiki/Qemu#haiku-with-networking

## Nightly images

- https://download.haiku-os.org/nightly-images/

## SSH and git clone

[Source](https://discuss.haiku-os.org/t/wanting-to-get-involved-but-cant-clone-repositories/14192/10)

```
mv ~/.ssh/* config/settings/ssh/

chmod og-r config/settings/ssh/*
```
Then use GUI menu `Applications/Styled Editor` to load `config/settings/ssh/config`
and replace all `/.ssh/` with `/config/settings/ssh/`

After that, it's possible to clone repos:
```
mkdir repos

cd repos

git clone git@github.com:user/repo
```

These files are still at original places, some like at Linux:
```
~/.gitconfig

~/.transifexrc
```
You can see git config values like user name and user email with:
```
git config -l
```

## Package Management

https://github.com/howinfo/howinfo/wiki/BSD#Haiku

## FreePascal

1. Install packages:
```
pkgman install fpcupdeluxe gdb
```
2. Click `Applications/FPCUPdeluxe`
3. Build newest fixes branches for FreePascal and Lazarus
4. At File Manager `Home/fpcupdeluxe/lazarus`, right click `lazarus`, Create link to Desktop. Close File Manager.
5. Double click Lazarus from desktop to start it.
6. Add Debugger from `/bin/gdb`

## OLD: FreePascal

From https://sourceforge.net/projects/freepascal/files/Haiku/3.2.0/

64bit:
```
wget https://sourceforge.net/projects/freepascal/files/Haiku/3.2.0/fpc-3.2.0.x86_64-haiku.tar/download

mv download fpc-3.2.0.x86_64-haiku.tar

tar -xz fpc-3.2.0.x86_64-haiku.tar

mkdir fpc

# Installer complains about directory not existing, so creating it
mkdir -p /boot/home/fpc/bin/grab_vcsa

cd fpc-3.2.0.x86_64

./install.sh

# Install to directory: /boot/home/fpc
```
32bit:
```
wget https://sourceforge.net/projects/freepascal/files/Haiku/3.2.0/fpc-3.2.0.i386-haiku.tar/download

mv download fpc-3.2.0.i386-haiku.tar

tar -xz fpc-3.2.0.i386-haiku.tar

mkdir fpc

# Installer complains about directory not existing, so creating it
mkdir -p /boot/home/fpc/bin/grab_vcsa

cd fpc-3.2.0.i386

./install.sh

# Install to directory: /boot/home/fpc
```

## Lazarus

Related: https://github.com/howinfo/howinfo/wiki/Amiga#programming-for-amiga

Maybe related: 
- https://github.com/LongDirtyAnimAlf/fpcupdeluxe/issues/691
- https://github.com/davidbannon/libqt5pas/issues/59

https://github.com/LongDirtyAnimAlf/fpcupdeluxe/releases

Problems starting fpcupdeluxe:
```
./fpcupdeluxe-x86_64-haiku-qt5

runtime_loader: /boot/home/fpcupdeluxe-x86_64-haiku-qt5/fpcupdeluxe-x86_64-haiku-qt5:
Could not resolve symbol 'QGuiApplication_setFallbackSessionManagementEnabled'
resolve symbol "QGuiApplication_setFallbackSessionManagementEnabled" returned: -2147478780
runtime_loader: /boot/home/fpcupdeluxe-x86_64-haiku-qt5/fpcupdeluxe-x86_64-haiku-qt5:
Troubles relocationg: Symbol not found
```

https://forum.lazarus.freepascal.org/index.php?topic=54010.30
```
git clone https://github.com/davidbannon/libqt5pas
```

## Experimental driver for RadeonGFX

- https://github.com/X547/RadeonGfx

- https://www.reddit.com/r/haikuOS/comments/107idge/haiku_now_is_hardware_accelerated_video_testing/

## BootManager

Haiku BootManager GUI. Similar to Linux GrubCustomizer GUI.

1. Type in terminal: `BootManager`
2. Check 1st partition as Windows, uncheck other unrelated Windows partition, and Haiku partition as checked

https://www.haiku-os.org/docs/userguide/en/applications/bootmanager.html

## Lunduke

- https://lunduke.substack.com/p/haiku-beta-4-the-definitive-review
- https://lunduke.substack.com/p/haiku-becomes-viable-for-daily-use
- https://lunduke.substack.com/p/haiku-week-begins-at-the-lunduke
- https://lunduke.substack.com/p/2017-interview-with-haikus-full-time
