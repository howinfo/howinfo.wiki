[Mono](Mono)

## Win4wine – Run Windows Shell as the Linux Desktop on Wine

- https://github.com/mikuta0407/win4wine
- https://news.ycombinator.com/item?id=50610743

## Wine 11 rewrites how Linux runs Windows games at kernel with massive speed gains

- https://www.xda-developers.com/wine-11-rewrites-linux-runs-windows-games-speed-gains/
- https://news.ycombinator.com/item?id=47507150

## Developer patches Wine to make Photoshop 2021 and 2025 run on Linux

- https://www.tomshardware.com/software/linux/developer-patches-wine-to-make-photoshop-2021-and-2025-run-on-linux-adobe-creative-cloud-installers-finally-work-thanks-to-html-javascript-and-xml-fixes
- https://news.ycombinator.com/item?id=46676170

## Wine Releases Framework Mono 6.14 in Taking over the Mono Project

- https://www.phoronix.com/news/Wine-Framework-Mono-6.14
- https://news.ycombinator.com/item?id=43313706

## Boxedwine is an emulator that runs Windows applications

- https://www.boxedwine.org
- https://news.ycombinator.com/item?id=41803418

## wine: could not load kernel32.dll, status c0000135

https://forum.manjaro.org/t/wine-could-not-load-kernel32-dll-status-c0000135/69811/2

(winetricks is not necessary)

### Install wine
```
sudo apt -y install wine
```

### Win32
```
mkdir -p ~/win32

export WINEPREFIX=$HOME/win32

export WINEARCH=win32 

export WINEPATH=$HOME/win32

wineboot --init

winetricks
```
### Win64
```
mkdir -p ~/win64

export WINEPREFIX=$HOME/win64

export WINEARCH=win64

export WINEPATH=$HOME/win64

wineboot --init

winetricks
```
