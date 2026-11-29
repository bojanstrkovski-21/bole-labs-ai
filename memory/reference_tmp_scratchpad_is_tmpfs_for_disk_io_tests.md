---
name: reference_tmp_scratchpad_is_tmpfs_for_disk_io_tests
description: The Claude scratchpad lives in /tmp (tmpfs), so a disk read/write speed test written there shows 0 disk activity; use /var/tmp and clean up
metadata:
  type: reference
---

`dd if=/dev/zero of=<scratchpad>/file oflag=direct` wrote into RAM and the System stats card showed `W 0 KB/s`. The same `dd` under `/var/tmp` (real disk) showed `W 381 MB/s`.

**Why:** found testing the disk-speed row (Session 55).

**How to apply:** for any I/O-counter test write the file under `/var/tmp` (or another real-disk path), delete it afterwards and `pkill -x dd` if interrupted. Check `df -T <path>` before trusting a disk test.
