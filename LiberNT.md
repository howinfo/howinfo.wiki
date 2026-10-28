[ReactOS](ReactOS)

[Qemu ReactOS 64bit with networking](Qemu#reactos-64bit-with-networking)

[Moxnox](Moxnox) - NT-Like, POSIX-Compatible OS

## LiberNT: ReactOS fork targeting Win11 compatibility

Important to read quickstart: https://libernt.com/quickstart/

<img src="https://howinfo.github.io/LiberNT/LiberNT.png" width="100%" height="auto" alt="Screenshot of LiberNT" />

- https://libernt.com
- https://news.ycombinator.com/item?id=50243914

1. Convert .vhd to .qcow2:
```
qemu-img convert -f vpc -O qcow2 LiberNT.vhd LiberNT.qcow2
```
2. Create start.sh to start like ReactOS 64bit:
```
qemu-system-x86_64 -m 3G -drive if=ide,index=0,media=disk,file=LiberNT.qcow2 \
-boot order=c \
-serial stdio -netdev user,id=n0 -device rtl8139,netdev=n0
```
## Resize disk

1. When installing LiberNT components:

<img src="https://howinfo.github.io/LiberNT/01_Components.png" width="100%" height="auto" alt="Screenshot of LiberNT Components to install" />

2. Error message that  there is not enough disk space:

<img src="https://howinfo.github.io/LiberNT/02_No_space.png" width="100%" height="auto" alt="Screenshot of LiberNT no disk space" />

<img src="https://howinfo.github.io/LiberNT/03_Current_space.png" width="100%" height="auto" alt="Screenshot of LiberNT current disk space" />

3. Shutdown LiberNT and Qemu. Resize disk:
```
qemu-img resize LiberNT.qcow2 +30G
```
LiberNT Quickstart https://libernt.com/quickstart/ shows that alternative way to resize at LiberNT Command Prompt with command:
```
lntexpandstorage /r
```
Instead, here we resize with GUI.

4. Start LiberNT and open Disk Management:

<img src="https://howinfo.github.io/LiberNT/04_Disk_management.png" width="100%" height="auto" alt="Screenshot of LiberNT disk management" />

5. Select C: to resize:

<img src="https://howinfo.github.io/LiberNT/05_C_resize.png" width="100%" height="auto" alt="Screenshot of C resize" />

6. Drag size handle from left to right edge biggest size:

<img src="https://howinfo.github.io/LiberNT/06_Drag_size.png" width="100%" height="auto" alt="Screenshot of resize disk with drag" />

7. After dragging to right, click resize:

<img src="https://howinfo.github.io/LiberNT/07_Resize.png" width="100%" height="auto" alt="Screenshot of resize disk with drag" />

https://libernt.com/quickstart/ shows that other way to resize is with command:
```
lntexpandstorage /r
```
## Installing more software

8. If you try to click "Install LiberNT", wizard shows this where it's not possible to do anything:

<img src="https://howinfo.github.io/LiberNT/08_Install_LiberNT_Empty.png" width="100%" height="auto" alt="Screenshot of install wizard" />

9. Open Command Prompt:

<img src="https://howinfo.github.io/LiberNT/09_Command_Prompt.png" width="100%" height="auto" alt="Screenshot of opening Command Prompt" />

10. According to error message at above step 2, after resize this command needs to be run:
```
%SystemRoot%\system32\oobe\oobe.exe /components
```
<img src="https://howinfo.github.io/LiberNT/10_Install.png" width="100%" height="auto" alt="Screenshot of Installing" />
