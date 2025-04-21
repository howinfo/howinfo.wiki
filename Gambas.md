## Gambas Basic website

https://gambas.sourceforge.net

## Compiling for other distros

https://gambaswiki.org/wiki/install?nh&l=en

## Related links, PPA packages, code and install info

https://github.com/wekan/hx/tree/main/prototypes/ui/gambas

## Compiling for Ubuntu 24.04

```
sudo apt-get update && DEBIAN_FRONTEND=noninteractive sudo apt-get install -y \
build-essential g++ automake autoconf libtool libbz2-dev libzstd-dev \
libmysqlclient-dev unixodbc-dev libpq-dev libsqlite3-dev libglib2.0-dev \
libgtk2.0-dev libcurl4-gnutls-dev libgtkglext1-dev libpcre3-dev \
libsdl-sound1.2-dev libsdl-mixer1.2-dev libsdl-image1.2-dev libxml2-dev \
libxslt1-dev librsvg2-dev libpoppler-dev libpoppler-private-dev \
libpoppler-glib-dev libpoppler-cpp-dev libasound2-dev libdirectfb-dev \
libxtst-dev libffi-dev libglew-dev libimlib2-dev libv4l-dev \
libsdl-ttf2.0-dev libgdk-pixbuf2.0-dev linux-libc-dev libgstreamer1.0-dev \
libgstreamer-plugins-base1.0-dev libcairo2-dev libgsl-dev libncurses5-dev \
libgmime-3.0-dev llvm-dev llvm libalure-dev libgmp-dev libgtk-3-dev \
libsdl2-dev libsdl2-mixer-dev libsdl2-ttf-dev libsdl2-image-dev \
sane-utils libdumb1-dev libssl-dev libqt5opengl5-dev libqt5svg5-dev \
libqt5webkit5-dev libqt5x11extras5-dev qtbase5-dev qtwebengine5-dev \
libwebkit2gtk-4.1-dev git qt6-svg-dev qt6-base-dev qt6-webengine-dev \
libmongoc-dev

./reconf-all

./configure -C --disable-keyring --disable-qt4 --disable-sqlite2

make -j$(nproc)

sudo make install
```

## Alternative: FreeBasic

- https://www.freebasic.net
- Linux, Windows etc GUI editor: https://github.com/XusinboyBekchanov/MyFbFramework
- Windows GUI editor: https://github.com/PaulSquires/WinFBE
- FBIDE:
  - `sudo apt -y install libwxbase3.0-dev libwxgtk3.0-gtk3-dev libwxsvg3`
  - https://github.com/gram15/fbide

## Alternative to MS Access

- PHP/MySQL based alternative to MS Access: https://www.nubuilder.com