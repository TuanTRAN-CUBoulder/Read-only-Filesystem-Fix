# initramfs Boot Failure and Read-Only Filesystem Repair

## Problem Summary

The system first showed this error while logged into Ubuntu:

```bash
mkdir: cannot create directory ‘test’: Read-only file system
```

A mount check showed the root filesystem with the `emergency_ro` mount option:

```bash
/dev/sda3 on / type ext4 (rw,relatime,emergency_ro)
```

This usually means the ext4 filesystem detected a serious error and may switch to read-only mode to protect itself.

After rebooting, the machine dropped into the **`(initramfs)`** shell instead of booting normally. This typically happens when Ubuntu cannot properly mount or trust the root filesystem during boot.

---

## Likely Cause

Most likely cause: **filesystem corruption on the root partition**.

The root partition in this case appeared to be:

```bash
/dev/sda3
```

---

## Recovery Steps from `(initramfs)`

### 1. Identify available partitions

```bash
blkid
```

What it does:
- Lists disks and partitions
- Shows filesystem types and UUIDs
- Helps confirm the correct Linux root partition

Optional quick check:

```bash
ls /dev/sd*
```

What it does:
- Lists detected disk devices and partitions such as `/dev/sda`, `/dev/sda1`, `/dev/sda3`

---

### 2. Repair the filesystem

```bash
fsck -fy /dev/sda3
```

What it does:
- Runs a filesystem check on `/dev/sda3`
- Attempts to repair filesystem metadata and consistency errors
- `-f` forces a full check
- `-y` automatically answers yes to repair prompts

Important:
- Run `fsck` on the **partition**, not the whole disk
- Correct: `/dev/sda3`
- Incorrect: `/dev/sda`

---

### 3. Reboot or continue boot

```bash
reboot
```

If that does not work, try:

```bash
exit
```

What it does:
- `reboot` restarts the machine
- `exit` leaves the initramfs shell and may let the boot process continue

---

## What This Means Overall

- The system entered **initramfs** because Ubuntu could not safely continue booting.
- The earlier read-only behavior strongly suggested filesystem trouble.
- `fsck` is used in initramfs because the root partition is not fully mounted there, which makes repair safer.
- If the repair succeeds, the system usually boots normally afterward.

---

## Short Summary

This issue was most likely caused by **filesystem corruption on `/dev/sda3`**. The fix is to boot into the `(initramfs)` shell, confirm the root partition, run `fsck -fy /dev/sda3`, and then reboot.
