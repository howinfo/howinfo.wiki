## Slow rsync copy speed

Q: How do I know if the problem is with the internal NVME ext4 disk or the external
Toshiba HDD 4 TB USB3 GPT ext4 disk when the rsync copy speed varies between 70 MB/s, 1 MB/s, 400kb/s?

## TLDR: Slow down copying speed

Note: Do not force immediate writes with `sudo sync` command, it will mess up hard drive cache and write operation with too much to do.

**Limit rsync speed:** If you are doing large copies to this disk,
you can use the `--bwlimit=40M` flag in rsync (limit e.g. 40 MB/s).
This prevents the disk's own cache from immediately clogging up and can actually
keep the overall copy smoother as the disk has time to chew through data
in the background without overwhelming the operating system's queues.

In practice, I needed to limit to 10 MB/s to make it
not slowing down to kb/s:
```
cd /media/user/BackupDisk

rsync -aur --progress --bwlimit=10M /home/user/files .
```

## Long answer

That kind of speed rollercoaster (70 MB/s $\rightarrow$ 1 MB/s $\rightarrow$ 400 KB/s)
in rsync copying is incredibly infuriating, but it's also a very classic symptom.
It's pretty safe to say that **the problem is with the external Toshiba HDD**, and not your internal NVMe drive.

The main reason for this is that Toshiba's 4 TB external 2.5-inch drives (like the Canvio series)
invariably use **SMR (Shingled Magnetic Recording)** technology.
SMR drives write data in overlapping patterns like roof tiles.
When you start copying, the drive uses its fast cache, so the speed is initially good.
When this cache fills up, or when you copy a lot of small files, the drive has to read,
modify, and rewrite entire tracks. At that point, the speed plummets to the
hundreds of kilobytes per second. An internal NVMe ext4 disk, on the other hand,
can read gigabytes of data per second, and it won't freeze up like that unless it's physically failing.

You can confirm the bottleneck in Linux with the following diagnostic steps:

### 1. Check the live situation with the `iostat` command

While rsync is running and the speed is crawling, open another terminal and run the command:

```bash
iostat -xz 1

```

*(If the command is not found, install it first: `sudo apt install sysstat`)*

Look at two columns in the output: **%util** (utilization) and **await** (waiting time in milliseconds).

* **Toshiba (e.g. `sdb`):** If `%util` is 100% and `await` is hovering in the hundreds or thousands
  of milliseconds, the external disk is doing everything it can and is definitely the bottleneck.
* **NVMe (e.g. `nvme0n1`):** If its `%util` is only a few percent, it's just lazily waiting for Toshiba to unload the data it's fed.

### 2. Isolate NVMe read speed

Let's make sure there are no read issues with the NVMe drive. You can test its read speed by bypassing
rsync and the external drive entirely by reading a large file into the "bit dump":

```bash
dd if=/path/nvme/drive/large/file of=/dev/null bs=1M count=2000 status=progress
```

If the NVMe is reading hundreds of megabytes or gigabytes per second at this point, it's perfectly fine.

### 3. Isolate Toshiba's write speed

Try writing a single large (e.g. 2GB) file directly from system memory (RAM) to the Toshiba:

```bash
dd if=/dev/zero of=/path/toshiban/disk/test.img bs=1M count=2000 status=progress && sync
```

If the speed starts out great (e.g. 80–100MB/s), but drops dramatically in the middle or
freezes for a long time during the `sync` phase at the end (where the cache is flushed to the disk),
this is a typical characteristic of an SMR disk.

### 4. Check system logs for hardware failures

Sometimes a faulty USB cable, loose connector, or a power saving feature on the USB port
will interrupt the connection, which will degrade the speed and may even corrupt the ext4 file system.
Check the logs with the command:

```bash
dmesg -T | grep -E -i "sd|usb|ext4|error"
```

If you see errors like `Buffer I/O error`, `Resetting USB device` or `link disconnect`, it is
a hardware problem (change the USB cable or try the USB port on the back panel of
the machine if it is a desktop). If the log is clean, it is purely a slow SMR disk.

The `iostat` graph and system log you provided give a completely watertight answer to this:
**the finger of blame points 100% to the external Toshiba HDD (`sda`)**.

Your internal NVMe disk (`nvme1n1`) is working perfectly fine, but it is "idling" waiting for Toshiba.

Here is a detailed analysis of what your data reveals:

### 1. The "Smoking Gun" of `iostat` results

Looking at the values ​​in your graph, there are two critical readings for the external disk (`sda`) that explain the speed drop:

* **`w_await` (Write operation wait time) is shocking: 2074 ms - 2241 ms.**

This means that when the system asks the external disk to write something, it takes the disk
**more than 2 seconds** (2100-2200 milliseconds) to complete *a single* write request.
A healthy and normal mechanical disk should typically have this value below 50-100 ms even under load.

* **`%util` (Utilization) is constantly above 100% (102% – 121%).**

The external disk is overwhelmed. It is doing everything it can mechanically and internally, and cannot accept any more data.

* **The write speed (`wkB/s`) has dropped to a low level.**

The graph shows moments when only 4 kB/s – 28 kB/s are being written to the disk, or at best only about
1 MB/s (`1024 wkB/s`), even though the utilization is at a standstill.

### 2. What is the NVMe disk (`nvme1n1`) doing at the same time?

Your internal NVMe disk is practically on vacation:

* Its **`%util` is only 1% – 7%**. So it is not being strained at all.
* Its read speed (**`rkB/s`**) is only about 1000–1400 kB/s (or ~1–1.4 MB/s). NVMe could read thousands
  of megabytes per second, but since rsync notices that the target (`sda`) is completely blocked,
  it only requests data from the NVMe disk this small bit at a time.

### 3. What does the system log (`dmesg`) tell us?

The log confirms that the device is recognized correctly:
`[sda] 7814037164 512-byte logical blocks: (4.00 TB/3.64 TiB)`

`TOSHIBA External USB 3.0`

The really good news in the logs is what **isn't** there: there are no `Buffer I/O error`,
`resetting USB device` or `EXT4-fs error` errors in the log.
This means that the USB cable is fine, the power supply is working, and the file system is not corrupted.

### Conclusion: This is typical SMR disk behavior

This confirms my previous suspicion: this is purely a **SMR (Shingled Magnetic Recording)** disk feature.

When the rsync copy started, the Toshiba's high-speed buffer memory (CMR zone)
filled up quickly (70 MB/s). When it got full, the disk's internal controller had to start reading, moving,
and rewriting the main loop magnetic tracks on the fly to fit the new data in.
This cleaning operation increased the disk's internal latency to over 2 seconds (`w_await`),
which dropped the effective rsync speed to hundreds of kilobytes.

**What can you do?**

1. **Let it spin:** The disk is not broken, it's just painfully slow at this point.
   It will finish rsync, but it will take a while.
2. **Limit rsync speed in the future:** If you are doing large copies to this disk,
   you can use the `--bwlimit=40M` flag in rsync (limit e.g. 40 MB/s).
   This prevents the disk's own cache from immediately clogging up and can actually
   keep the overall copy smoother as the disk has time to chew through data
   in the background without overwhelming the operating system's queues.
