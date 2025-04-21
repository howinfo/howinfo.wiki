## News

Newest News:

- https://www.redox-os.org/news/release-0.9.0/
- https://news.ycombinator.com/item?id=41488154
- https://lunduke.locals.com/post/6093962/redoxos-https-www-redox-os-org-news-release-0-9-0-https-news-ycombinator-com-item-id-414?aid=9354810
- They ported Helix and Nano. Respect. They moved to a POSIX style file system. Respect. A simple web server is included? They know their audience. Nice.
- Uses the BSD style pkg command. Approve. The list of recipes is here: https://gitlab.redox-os.org/redox-os/cookbook/-/tree/master/recipes?ref_type=heads
- YIPPEE ! I always use Nano to edit my code, it's my IDE of choise. Now RedoxOS is ready for production use !

Old News:

https://www.redox-os.org/news/this-month-240131/

## Download newest build

https://gitlab.redox-os.org/redox-os/redox/-/artifacts

## Linux and Windows

https://doc.redox-os.org/book/ch02-01-running-vm.html

```
unzip artifacts.zip

7z x build/img/redox_desktop_master_harddrive.img.zst

mv redox_desktop_master_harddrive.img redox.img
```
Login with:
```
username: user
password: root
```

## Mac M1

To start at macOS M1 etc, from Linux command do not include `-enable-kvm -cpu host`, so it is:

```
brew install qemu

SDL_VIDEO_X11_DGAMOUSE=0 qemu-system-x86_64 -d cpu_reset,guest_errors -smp 4 -m 2048 \
    -chardev stdio,id=debug,signal=off,mux=on,"" -serial chardev:debug -mon chardev=debug \
    -machine q35 -device ich9-intel-hda -device hda-duplex -netdev user,id=net0 \
    -device e1000,netdev=net0 -device nec-usb-xhci,id=xhci \
    -drive file=/Users/Downloads/Redox/redox.img,format=raw
```