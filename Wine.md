[Mono](Mono)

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
