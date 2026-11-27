---
title: Manually Recover a Boot Partition
---

# Manually Recover a Boot Partition

<small>_We decided to write this after two people asked for help on the same day for this very same reason..._</small>

In the event that you are unable to boot into Bazzite because the boot partition is missing files or outright missing, the following process should help you recover.

!!! warning

    This will be a very involved process with a lot of terminal stuff. If this is not a system with a lot of data you haven't backed up or can't, it might be easier to just copy stuff out and reinstall the whole system.

## Assess the damage

Boot the system from a Bazzite live image. Open Disks and a terminal session.

!!! note

    Once in the live desktop, open this page in a browser there. This will allow you to copy and paste commands rather than having to type everything manually, thus reducing the chance of error.

### In the Disks app

The key information to be looking for is the current state of the EFI System Partition, or ESP. The ESP holds the early-stage files required for booting, and if you are reading this article, it is quite likely that something bad has happened to them.

Once in Disks, check the drive on which Bazzite is installed, and note what partitions are currently on them.

A default Bazzite install should have a layout that usually looks like this:

![](../../img/bazzite_default_disk_layout.png)

In this case, Partition 1 is the ESP, Partition 2 is the boot partition, and Partition 3 is the (LUKS enabled) root partition. Note the device paths (like `/dev/nvme0n1p1`) in the screenshot for the relevant partitions - you will need to type them everywhere later.

!!! warning
    This guide mainly concerns dealing with the ESP. It is *not impossible* that in some cases the boot partition may also be broken in some way. The following method is only tested with a missing ESP and an intact boot partition.

#### If you see the ESP

1. Mount the ESP by choosing <key>▶</key>, and click on the blue link to open the drive in the file manager.
2. From there, navigate to the `EFI` folder and check its contents.
