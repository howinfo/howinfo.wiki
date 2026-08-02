## Twenty Years of RISC OS Open

- https://www.riscosopen.org/news/articles/2026/06/20/twenty-years-of-risc-os-open
- https://news.ycombinator.com/item?id=49143967

## "Moonshots" Initiative to Secure the Future of RISC OS

- https://www.riscosopen.org/news/articles/2025/03/28/moonshots-initiative-to-secure-the-future-of-the-os
- https://news.ycombinator.com/item?id=43514803

## RISC OS Direct 5.31 released at 2024-10-24 for RasPi4 and below

Includes RISC OS Developments’ new JavaScript, CSS and HTML 5 compliant web browser (“Iris”) to deliver a modern web experience to RISC OS. This can be used in conjunction with the Wifi portal support to log in to wifi networks, as well as normal web browsing duties.

https://riscosopen.org/forum/forums/1/topics/19545

1) Download RISC OS Direct, and write image to microSD card, in this case, unmounted sdc:

```
sudo umount /dev/sdc1 /dev/sdc2

sudo dd if=RISCOS_DIRECT_528_Jan_21.img of=/dev/sdc bs=20M conv=sync status=progress

sudo sync
```

2) At Linux laptop, have update file Direct_531_upg.zip at directory, where starting PHP server, with IP address of Linux laptop:

```
sudo apt -y install php8.3-cli

php -S 192.168.0.10:8000 -t .
```

3) At RISC OS, use `!PackMan` to install `wget`, and press `F12`, write to bottom of screen terminal commands to download update:

```
wimptask wget -t1 -T5 https://192.168.0.10:8000/Direct_531_upg.zip
```

(That wget tip is from https://riscosopen.org/forum/forums/11/topics/9355#posts-68698)

4) From `SD:0`, drag `Direct_531_upg/zip` to `RAM`

5) Click `RAM` , `Direct_531_upg/zip`, `Prepare`

6) Open `Disk` and drag all it's inner contents over to `SD:0` so it copies all to same `!Boot` etc directories

7) From that same `RAM` disk open directory `ROM` and double click `!OSupgrade` to upgrade ROM. Wait it does something, and do what it says. Then, shutdown reboot couple of times, so that temporary files get removed successfully.

## History

RISC OS started at 1987, and requires ARM CPU, like RasPi1-RasPi4. RISC OS takes its name from the reduced instruction set computer (RISC) architecture it supports. RISC OS has some ARM assembler code, it's not easy to port to other CPU.

https://en.wikipedia.org/wiki/RISC_OS

RISC-V CPU started at 2010. RISC-V is different CPU than ARM, so I presume emulating is slow https://www.marutan.net/rpcemu/index.php

https://en.wikipedia.org/wiki/RISC-V

https://lunduke.locals.com/post/6284327/riscos-iris-browser-modern-web-risc-os-direct-5-31-released-at-2024-10-24-for-raspi4-and-b?aid=9612440
