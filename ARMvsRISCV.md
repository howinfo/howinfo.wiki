## TLDR

Usually, arm64 devices (like RasPi) have better drivers, and are faster, than RISC-V. RISC-V is still very new.

CPU comparison: https://www.wevolver.com/article/risc-v-vs-arm

There are many new arm64, RISCV etc laptops, SBCs etc being announced often.

Complete list and reviews of SBCs at https://explainingcomputers.com

For more reviews, search from YouTube.

## Laptops

### arm64 Apple Silicon Mac

With Apple, possibilities to change any parts is very limited, because Apple tries to make their devices less fragile:

https://lunduke.locals.com/post/5689787/apple-repairability-reliability-improvelocals-i-tried-it-was-not-possible-to-add-this-video

Linux for arm64 Mac:

https://asahilinux.org

Alternative Distros. Also look at wiki menu for M1/M2/M3 Series Feature Support.

https://github.com/AsahiLinux/docs/wiki/SW%3AAlternative-Distros

M1 Air is silent.

2024-06-18 About features, for example, M1 Mini can be connected with HDMI to external display. M1 Air can not yet, only with laggy Chromecast way it's possible to connect. M1 Air has only 2 USB-C/Thunderbolt ports. With same USB-C extender (that has 2 HDMI ports, Ethernet, 2 USB3, 2 USB2, USB-C) at macOS it's only possible to connect to one external display, other HDMI port shows same image. At Windows laptop, with same USB-C extender it's possible to connect to 2 external displays.

https://github.com/howinfo/howinfo/wiki/Asahi

https://github.com/howinfo/howinfo/wiki/Apple

### arm64 Microsoft Laptop

It seems that new MS Win11arm laptop has fans, that sometimes produces some little sound. For me, it's not competition to M1 Air, that is completely silent, no fans, stays cool, no warming up. I'm happily using M1 Air 16 GB RAM 256 GB disk divided to macOS/Asahi Ubuntu dual boot, running Ubuntu 24.04 currently, where I upgraded some days ago, when got upgrading to 24.04 popup.

Review, about laptop having fans: https://www.youtube.com/watch?v=hbb3yn7G_iQ

https://lunduke.locals.com/post/5688340/win11arm-fan-it-seems-that-new-ms-win11arm-laptop-has-fans-that-sometimes-produces-some-little

Full Keynote: Introducing Copilot+ PCs https://www.youtube.com/watch?v=aZbHd4suAnQ

### Intel/AMD/RISC-V Framework

https://frame.work/blog/introducing-a-new-risc-v-mainboard-from-deepcomputing

https://frame.work/products/deep-computing-risc-v-mainboard

https://news.ycombinator.com/item?id=40718124

### RISC-V DC-ROMA

For a potentially cheaper alternative to Framework, there is this from DeepComputing itself:

https://canonical.com/blog/worlds-first-risc-v-laptop-gets-a-massive-upgrade-and-equips-with-ubuntu

### arm64 Snapdragon X Elite on the Asus Vivobook S15

For Windows users.

https://www.youtube.com/watch?v=rSx0WZfDbE0

### arm64 laptop for running RISC OS

https://www.riscosopen.org/content/downloads

https://pine64.org/devices/pinebook_pro/

https://pine64.org/devices/pinebook/

## SBC Single Board Computers

Complete list and reviews of SBCs at https://explainingcomputers.com

### arm64 OrangePi

For developers, most critical is amount of RAM. 16 GB RAM is minimum to be able to run modern webbrowser and other development tools. 8 GB RAM is too little, browser crashes.

For writing this comment, currently I'm using OrangePi 5, 16 GB RAM, 120 GB microSD, (somewhere is also my 1 GB NVME disk that I will change to boot from) with Ubuntu 24.04 arm64, it's very stable, quiet with passive cooling, has very many ports, and did cost about 160 euro.

https://github.com/howinfo/howinfo/wiki/OrangePi

There is also OrangePi with 32 GB RAM:

http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-5-plus-32GB.html

## RISC-V LicheePi

There are LicheePi laptops, SBC, servers, etc: https://sipeed.com/licheepi4a

My LicheePi4A has only 8 GB of internal storage, and 8 GB RAM, installing OS takes many steps:

https://github.com/howinfo/howinfo/wiki/LicheePi4A

## RISC-V MangoPi

MangoPi is similar to Raspberry Pi Zero with 0.5 Gb RAM:

https://github.com/howinfo/howinfo/wiki/MangoPi

## RISC-V BananaPi

There is review of Banana Pi BPI-F3: Octa Core RISC-V SBC Running Bianbu OS. It seems to be stable and display accelerated, for developer use:

https://www.youtube.com/watch?v=GZGryhBnkV0