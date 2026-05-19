# 1) Check that drive is at USB3 port

```
lsusb -t
```
If 480M (480 Mbps), it is USB 2.0 speed. Change different port, if possible.

If 5G or 10GB, it USB 3 speed.

# Driver: usb-storage vs uas

```
lsusb -t

/:  Bus 004.Port 001: Dev 001, Class=root_hub, Driver=xhci_hcd/2p, 10000M
    |__ Port 001: Dev 002, If 0, Class=Mass Storage, Driver=usb-storage, 5000M
```
A little note about the driver (usb-storage)

The output shows that the disk uses the traditional usb-storage driver
instead of the newer and more efficient uas driver (USB Attached SCSI Protocol).

The output shows that the disk uses the traditional usb-storage driver
instead of the newer
and more efficient uas driver (USB Attached SCSI Protocol).

- uas can handle multiple command lines at the same time, which speeds up data transfer.
- Not all external hard drive enclosures (or Toshiba's internal USB bridges) support
the UAS protocol, or Linux may block it due to bugs in some chipsets.
- usb-storage is a bit slower and uses more CPU power, but even
it should easily be able to reach speeds of 80–130 MB/s on a mechanical disk.
That in itself does not cause a drop to the kilobyte level.

# 2) HDD rescue

With SpinRite https://grc.com/spinrite option 2, rescue unreadable data.

# 3) Increase disk space: MBR to GPT

1. Install gdisk and start it. It converts MBR to GPT when starting. For example, disk at sda:
```
sudo apt-get -y install gdisk

sudo umount /dev/sda

sudo gdisk /dev/sda
```
2. Press `w` to write to disk.

# 4) Optional: If you above did not use sda, but wrong sda1

Fixing wrong partition table:

1. Reboot.

2. Look what there is some FSTYPE.

a) If it's ntfs/ext4/exfat, it's OK.

```
sudo lsblk -f
```

b) If it's empty, you used wrong sda1.

1. Install testdisk:
```
sudo apt-get -y install testdisk
```
2. Run testdisk:
```
sudo testdifk
```
3. Select `[Create]` to create logfile.

4. Select your disk select `[Proceed]`.

5. It suggests partition type. Select `[EFI GPT]` (because you converted it already to GPT).

6. Click `[Analyse]` and after that `[Quick Search]`

7. Testdisk scans disk and finds origna filesystem (for example ntfs/ext4 etc).

8. After if finds it, you can press `P` to see file listing (to make sure files are three).

9. If partition found and files visible, press Enter and finally `[Write]`.
   This writes partitions to disk.

10. But if this happens:

```
$ sudo partprobe /dev/sda1

Error: Partition(s) 1, 2, 3, 4, 5, 6, 7, 8, 9,
10, 11, 12, 13, 14, 15, 16, 17, 18, 19,
20, 21, 22, 23, 24, 25, 26, 27, 28, 29,
30, 31, 32, 33, 34, 35, 36, 37, 38, 39,
40, 41, 42, 43, 44, 45, 46, 47, 48, 49,
50, 51, 52, 53, 54, 55, 56, 57, 58, 59,
60, 61, 62, 63, 64 on /dev/sda1 have been
written, but we have been unable to inform
the kernel of the change, probably because
it/they are in use. 
As a result, the old partition(s) will remain in use.
You should reboot now before making further changes.

$ sudo lsblk -f | grep sda1

└─sda1
```
Oops, now we've hit a small pitfall, but don't worry
- this is still completely solvable!

You can immediately see what happened from that error message:
you've run the `partprobe` command (and very likely also
the gdisk transformation before) directly on the /dev/sda1
partition (the partition), when it should have been run on
the entire `/dev/sda` (the physical disk without a number).

Because the command was run inside a partition, Linux now
thinks that there is a new partition table and
64 subpartitions inside the sda1 partition
(like a virtual disk inside a disk).
That's why the kernel went completely nuts and `lsblk -f` shows empty.

Let's fix it step by step:

1. Restart your computer (Required)

The kernel directly states that it won't update data on the fly because the disk is locked in this confusing state.

Restart your machine now. This will clear the Linux cache of this incorrect "partition within a partition" information.

2. Check the situation after reboot

Once the machine has booted, open a terminal and run the command without filters to see the entire disk structure:

```
sudo lsblk
```

Look at what sda looks like. Is it just sda1, or are there any strange subpartitions that have woken up underneath?

3. Repair with TestDisk

Since gdisk probably managed to write the new GPT header directly to the beginning of the sda1 partition,
it messed up the initial blocks of the file system (like NTFS/ext4).
The data is still there behind, but we need TestDisk to fix the actual boundaries of the disk.

Install TestDisk (if you haven't done so yet):

```
sudo apt update && sudo apt install testdisk
```

4. Launch the program:

```
sudo testdisk
```

5. Select `[Create]` and press Enter.

IMPORTANT: Select the entire disk `/dev/sda` (Toshiba) from the list, DO NOT select `/dev/sda1`. Select `[ Proceed ]`.

6. The program will detect the disk. Select `[EFI GPT]` (if the disk is over 2 TB) or if it suggests `[Intel]` (MBR), select it.

7. Select `[Analyse]` and then `[Quick Search]`.

8. TestDisk will start scanning the disk and look for fragments of the original file system that existed before the conversion.

When it finds the original partition in green text (e.g. HPFS - NTFS or Linux ext4 depending on what the disk was originally):

Press the letter `P` (on the highlighted partition). If you see your own files, you have saved the situation!

9. Press `Q` to return to the search.

10. Press Enter to continue.

11. Finally, select [ Write ] to write the original, working partition information back to the disk (in the correct location, i.e. /dev/sda).

11. Reboot your machine once more.

12. So first reboot your machine to reset the kernel, and let us know what sudo lsblk looks like afterwards!

```
$ sudo lsblk

NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    0   3,6T  0 disk 
└─sda1        8:1    0   3,6T  0 part 
nvme1n1     259:0    0 953,9G  0 disk 
├─nvme1n1p1 259:1    0   512M  0 part /boot/efi
└─nvme1n1p2 259:2    0 953,4G  0 part /
nvme0n1     259:3    0 931,5G  0 disk 
└─nvme0n1p1 259:4    0 931,5G  0 part  
```
13. Good news: the reboot did its job and removed
the kernel node state. Those 64 ghost partitions
are gone, and the disk now shows up cleanly:

* **`sda`** (physical disk, 3.6 Terabytes)
* **`sda1`** (one large partition, 3.6 Terabytes)

14. Since `sda1` is already marked as 3.6 Terabytes
(i.e. the entire disk), `gdisk` was able to convert
the table to GPT format and extend the partition boundaries.

15. Next, let's check if Linux recognizes the contents
of the partition (file system) and if the data is stored.

Run this command in the terminal:

```bash
sudo blkid /dev/sda1

```

*(Alternatively, you can run the command `sudo lsblk -f /dev/sda1`)*

16. What should we do with the result?

a) If the command prints something like `TYPE="ntfs"`, `TYPE="ext4"` or `TYPE="exfat"**`
The file system is intact! You can try mounting it safely (read-only, just to be safe) with the command:

```bash
sudo mount -o ro /dev/sda1 /mnt

```

After that, use the command `ls /mnt` to see if your `Videos` folder is there.

b) If the command prints nothing or gives an error

1. This means that the partition boundaries have moved and the starting point
of the file system is lost. In that case, run **TestDisk** directly on the entire disk:

```bash
sudo testdisk

````

2. Select **/dev/sda** as the device (not sda1), select
`[ EFI GPT ]` -> `[ Analyse ]` -> `[ Quick Search ]`.

3. When it finds the original partition, press `P` to check the files, and if they are visible, select `Write`.

Q: What does `sudo blkid /dev/sda1` print?

A:

```
$ sudo blkid /dev/sda1
/dev/sda1: PTUUID="...." PTTYPE="gpt" PARTLABEL="BackupDisk" PARTUUID="...."
```

4. This completely confirms our suspicions: the output of the `blkid` command
`PTTYPE="gpt"` reveals that **a completely new GPT partition table has been
accidentally created inside the **/dev/sda1` partition**.

5. As a result, Linux sees the partition as if it were a new, empty disk,
and the original file system (and your data) are now hidden behind this accidentally created table.

6. Don't worry - your data is still there. Now let's fix the situation with **TestDisk**,
which will find the beginning of the original file system and make it visible again.

7. Repair instructions with TestDisk

Execute the following commands carefully, step by step:

1. Start TestDisk

```bash

```

2. Create a log file

Select **`[ Create ]`** and press Enter.

3. Select the RIGHT disk

There are several devices in the list. Use the arrow keys to select
the entire physical disk **`/dev/sda`** (the one with a size of about 4000 GB / 3.6 TiB).

* *Do not select `/dev/sda1`, but specifically `/dev/sda`.*
* Select **`[ Proceed ]`** at the bottom and press Enter.

4. Select the partition table type

The program will try to guess the old table type and suggest it
(usually the bottom line says *Hint: Intel* or *Hint: EFI GPT*).

* If it suggests **`[ EFI GPT ]`**, select it. (If the disk was originally MBR,
you can also select `[ Intel ]`, but let's try GPT first). Press Enter.

5. Analysis

Select **`[ Analyse ]`** and press Enter. The program will show the current (confused) state of the disk.

6. Quick Search

Select **`[ Quick Search ]`** from below and press Enter.

7. What do you do when the search is complete?

TestDisk will start scanning the disk with green text. When it finds the original partition
(it will probably say something like `HPFS - NTFS` or `Linux` depending on what format
the disk was in before this operation):

1. **Check files:** Move the selection bar to the found partition and press **`P`** (lowercase p on your keyboard).
2. The program will open a list of your files. If you see your `Videos` folder or other familiar data there,
   **the situation is saved!** 3. Press **`Q`** to exit the file list back to your partition.
3. Press **Enter**.
4. Finally, use the arrow keys to select **`[ Write ]`** from below and press Enter. This will write the correct
   partition structure back to the beginning of the disk and destroy its accidentally created internal GPT table.
5. Confirm by pressing **`Y`** (yes).

8. Finally, when TestDisk is finished, close it and **reboot your computer**. After rebooting, the original partition
should appear back on the Linux Mint desktop and the files should be intact.

9. Q: Let us know if TestDisk found the partition and if the files are visible by pressing `P`!

A:

```
 TestDisk 7.1, Data Recovery Utility, July 2019

Christophe GRENIER <grenier@cgsecurity.org>

https://www.cgsecurity.org

   P Linux filesys. data         2046 7814035453 7814033408 [BackupDisk]

Can't open filesystem. Filesystem seems damaged.
```

10. This message is completely logical in this situation, so don't worry.
    TestDisk just found the beginning of the `BackupDisk` partition that
    was created in the wrong place, but because its file system is broken
    (it was written over old data), TestDisk cannot open it with the `P` key.

11. We now need to bypass this broken partition and search the disk for the
    **original file system** that was there before this node.
    It is stored in the core of the disk, and to find it, TestDisk's
    more powerful search driver is used.

Do this:

1) Start Deeper Search

1. Press **Enter** to move forward from that error message.
2. You will reach a screen with options at the bottom (such as *Quit*, *Write*, etc.).
3. Use the arrow keys to select **`[ Deeper Search ]`** and press Enter.

2) Let the program search (This may take a while)

`Deeper Search` will start scanning the disk sector by sector. It ignores that
corrupted `BackupDisk` table, but instead searches for the so-called
**backup superblocks** of the original file system (e.g. ext4 or NTFS),
which are always stored deeper on the disk, even if the beginning of the disk is messed up.

* Since this is a 4 TB disk, a full search can take hours.
* **Watch the screen:** TestDisk will start listing the partitions it finds
as the search progresses. You can often interrupt the search by pressing
**`Stop`** or **`Q`** if you see a new partition appear in the list that
*doesn't* have that `BackupDisk` name (e.g. just `Linux` or `HPFS - NTFS`,
depending on what the original disk format was).

3. Test the original partition

When `Deeper Search` finds the new (old) partition:

1. Use the arrow keys to navigate to it.
2. Press **`P`**.
3. If TestDisk now displays a green/white list of your files (like that `Videos` folder) instead of an error message, you've found the right target!
4. Press **`Q`** to return from the file list to its partition.
5. Press **Enter** and select **`[ Write ]`** at the bottom to save this working structure.

Q: Run `Deeper Search`. If something other than that non-working `BackupDisk`
appears in the list, let us know what the line looks like!

A:
```
TestDisk 7.1, Data Recovery Utility, July 2019
Christophe GRENIER <grenier@cgsecurity.org>
https://www.cgsecurity.org

Disk /dev/sda - 4000 GB / 3726 GiB - CHS 3815447 64 32
Analyse cylinder  8000/3815446: 00%

  Linux filesys. data          2046 7814035453 7814033408 [BackupDisk]
  Linux filesys. data          2048 7814035455 7814033408 [BackupDisk]
  Linux filesys. data          2046 7814035453 7814033408 [BackupDisk]
  Linux filesys. data          2048 7814035455 7814033408 [BackupDisk]
  Linux filesys. data          2046 7814035453 7814033408 [BackupDisk]
  Linux filesys. data          2048 7814035455 7814033408 [BackupDisk]
  Linux filesys. data          2046 7814035453 7814033408 [BackupDisk]
  Linux filesys. data          2048 7814035455 7814033408 [BackupDisk]
  Linux filesys. data          2046 7814035453 7814033408 [BackupDisk]
  Linux filesys. data          2048 7814035455 7814033408 [BackupDisk]
  Linux filesys. data          2046 7814035453 7814033408 [BackupDisk]
  Linux filesys. data          2048 7814035455 7814033408 [BackupDisk]
  Linux filesys. data          2046 7814035453 7814033408 [BackupDisk]
  Linux filesys. data          2048 7814035455 7814033408 [BackupDisk]
  Linux filesys. data          2046 7814035453 7814033408 [BackupDisk]
  Linux filesys. data          2048 7814035455 7814033408 [BackupDisk]
```
**Stop this scan immediately (press `Q` or select `Stop`).**

As you can see in the image, the scan is at **00%** (`8000/3815446`),
and it just keeps repeating that same bad `BackupDisk` partition line
by line over and over again. Since this is a 4TB slow SMR disk,
this deep scan would take weeks at this rate, and it won't find
anything new because of that faulty GPT thread.

Since the disk is not formatted, but its partition table is only
on the node, the data is still there. We just need to override
this automatic scan and tell TestDisk more specifically what to look for.

Here's how:

1) Stop the scan and return to the main menu

1. Press **`Q`** as many times as you need to get back to the TestDisk home screen
   (the menu that shows the options *Analyze*, *Advanced*, *Geometry*, etc.).

2) Try the advanced setting

If the file system header is corrupted, most file systems (such as NTFS or ext4) keep a
**backup copy** (Backup Boot Sector / Superblock) at the end of the disk. To get it directly:

1. From the TestDisk main menu, select **`[ Advanced ] Filesystem Utilities`** and press Enter.
2. If the program shows the `BackupDisk` partition in the list, move the selection to it.
3. Look at the options at the bottom:
* **If the disk was originally in Windows format (NTFS):** Select **`[ Boot ]`** at the bottom.
  If the program reports that the *Backup boot sector* is OK, select **`[ Backup BS ]`**
  (this will copy the intact backup to replace the broken one).
* **If the disk was originally formatted in Linux (ext4):** Select **`[ SuperBlock ]`**
  from the bottom. The program will list a bunch of numbers (alternative superblocks).
  You can try to repair the partition using them.

In order to give you completely correct command line instructions outside of TestDisk,
I need to know one critical thing about the disk's history:

Q: **What file system (format) was originally used on this 4 TB Toshiba disk before this rsync and partition mess happened?**
Was it a store-bought Windows-compatible disk (**NTFS** / **exFAT**) or did you format it yourself for Linux (**ext4**)?

A:
```
 ext4.

TestDisk 7.1, Data Recovery Utility, July 2019
Christophe GRENIER <grenier@cgsecurity.org>
https://www.cgsecurity.org

Disk /dev/sda - 4000 GB / 3726 GiB - CHS 3815447 64 32

     Partition                  Start        End    Size in sectors
  Linux filesys. data         2048 7814035455 7814033408 [BackupDisk] [PacketB
superblock 32768, blocksize=4096 [BackupDisk]
superblock 98304, blocksize=4096 [BackupDisk]
superblock 163840, blocksize=4096 [BackupDisk]
superblock 229376, blocksize=4096 [BackupDisk]
superblock 294912, blocksize=4096 [BackupDisk]
superblock 819200, blocksize=4096 [BackupDisk]
superblock 884736, blocksize=4096 [BackupDisk]
superblock 1605632, blocksize=4096 [BackupDisk]
superblock 2654208, blocksize=4096 [BackupDisk]
superblock 4096000, blocksize=4096 [BackupDisk]

To repair the filesystem using alternate superblock, run
fsck.ext4 -p -b superblock -B blocksize device 
```

This is the best thing that can happen in this situation! TestDisk directly found your ext4 filesystem **backups** (Superblocks).

Since the filesystem's "pre-read" main header (main superblock) was damaged in that partition crash,
ext4 fortunately always has multiple copies of this data stored deeper on the disk.
The data should be completely fine as long as we restore the main header using these copies.

You can close TestDisk (press `Q` until you are back at the Linux command line).
We will perform the repair directly with Linux's own `fsck` tool according to the instructions provided by TestDisk.

Run the following command in a terminal:

```bash
sudo fsck.ext4 -y -b 32768 -B 4096 /dev/sda1

```

### What does this command do?

* **`-b 32768`**: Tells the system to use the first backup found by TestDisk (sector 32768) in place of the corrupted master header.
* **`-B 4096`**: Sets the block size to 4096 bytes, which TestDisk detected.
* **`-y`**: Automatically answer "yes" to all repair questions. This is **critical**, otherwise you will have to
  press the Y key hundreds of thousands of times while the system repairs file references.

### What happens next?

1. Text will start to sizzle on the screen as `fsck` repairs the file system tree and restores the correct data.
   This may take several minutes depending on the size of the disk.
2. If the command complains something like *"superblockist 32768 is wrong"*, you can try the next number
   in the list by changing the command number to **`98304`**:
```bash
sudo fsck.ext4 -y -b 98304 -B 4096 /dev/sda1

```
When the command completes and returns you to a blank command prompt, the file system has been repaired.
You can then try mounting the disk normally from the Linux Mint file manager
(or with the command `sudo mount /dev/sda1 /mnt`), and you will be able to access your `Files` folder!

Is all space now used after converting MBR to GPT?

```
df -h
dev/sda1            3.6T  1.9T  1.6T  54% /media/user/BackupDisk
```

**Yes, it is! All disk space is now fully usable.**

Your `df -h` output confirms this directly:

* **Size: 3.6T** – This is the actual usable capacity of a 4TB hard drive in Linux
  (manufacturers report the size in decimal, but Linux calculates it in binary TiB bytes,
  so 4,000,000,000,000 bytes is exactly ~3.64 TiB). This means that the partition now spans the entire physical disk.
* **Free: 1.6T** – You now have well over a terabyte and a half of completely clean, free space waiting for files.

If the disk had remained in the old MBR format, that size column would stubbornly read **2.0T** at most.
Since it now shows **3.6T**, the conversion to GPT format and the partition extension were a complete success.

No further adjustments need to be made to the disc, it is ready to use!
