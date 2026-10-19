## Free Pascal compiler now supports dynamic packages

- https://www.getlazarus.org/dynamic/
- https://news.ycombinator.com/item?id=50144066

## Lazarus MDI

- Package/Install: dockedformeditor, AnchorDocking, AnchorDockingDsgn

## HeidiSQL Available Also for Linux

- https://www.heidisql.com/forum.php?t=44068
- https://news.ycombinator.com/item?id=44125793

## Lazarus 4.0

- Getting Started with Lazarus 4.0: IDE Tour + Installing Packages
  - https://www.youtube.com/watch?v=zBImv-TjIzg
- A new Lazarus arises – for the fourth time – for Pascal programming fans
  - https://www.theregister.com/2025/05/09/new_lazarus_4/
  - https://news.ycombinator.com/item?id=43952057

## Lazarus 4.0 RC1 has MDI

- MDI = Multiple-document interface https://en.wikipedia.org/wiki/Multiple-document_interface
- https://forum.lazarus.freepascal.org/index.php/topic,69059.0.html

## Apple Silicon

- Download from, and readme for install info: https://download.lazarus-ide.org/Lazarus%20macOS%20aarch64/Lazarus%204.0RC1/

1. Permissions to compiler:

```
xarttr -cr fpc-3.2.2.intelarm64-macosx.dmg
```

2. Install above package with double click and wizard.

3. Drag Lazarus to directory Applications.

4. Permissions to Lazarus to open:
```
cd /Applications/lazarus

xattr -cr lazarus

xatrr -cr lazarus.app
```
