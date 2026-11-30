---
title: Manually Recover a Boot Partition
---

# Manually Recover a Boot Partition

<small>_We decided to write this after two people asked for help on the same day for this very same reason..._</small>

In the event that you are unable to boot into Bazzite because the boot partition is missing files or outright gone, the following process should help you recover.

!!! warning

    This will be a very involved process with a lot of terminal stuff, some of them capable of damaging other data irreversibly if done wrong, so **tread very carefully**. If this is not a system with a lot of data you haven't backed up or can't, it might be easier to just copy stuff out and reinstall the whole system.

## Relevant scenarios

- The system boots directly into Windows and no longer shows the option to boot into Bazzite, commonly right after a Windows update.
- You deleted the boot partition for any reason. This does not usually immediately lead to issues, but once you reboot, things will start blowing up.

## Assess the damage

Boot the system from a Bazzite live image. Open Disks and a terminal session.

!!! note

    Once in the live desktop, open this page in a browser there. This will allow you to copy and paste commands rather than having to type everything manually, thus reducing the chance of error.

### In terminal

Try the following command to check if the firmware remembers the Bazzite boot entry.

```console
$ sudo efibootmgr | grep -i Fedora
Boot0000* Fedora        HD(1,GPT,8e622d03-9d13-46d6-afa2-58ffe848b500,0x800,0x12c000)/\EFI\fedora\shimx64.efi
```

If one such entry exists, then the answer is yes - it is more likely that the relevant EFI files are missing or damaged, and the following steps will address them.

If not, the entry will need to be regenerated.

### In the Disks app

The key information to be looking for is the current state of the EFI System Partition, or ESP. The ESP holds the early-stage files required for booting, and if you are reading this article, it is quite likely that something bad has happened to them.

Once in Disks, check the drive on which Bazzite is installed, and note what partitions are currently on them.

A default Bazzite install should have a layout that usually looks like this:

![](../../img/bazzite_default_disk_layout.png)

In this case, Partition 1 is the ESP, Partition 2 is the boot partition, and Partition 3 is the (LUKS enabled) root partition. Note the device paths (like `/dev/nvme0n1p1`) and UUIDs (like `A3E8-ED46` or `80f00650-6d7b-48f6-aec9-18d331609c50`) in the screenshot for the relevant partitions - you will need to use them later. Copy them to a text editor if necessary.

In case it looks different, here is a quick pattern: a several-hundred-MB (usually 600, 260 or 100) FAT partition, a 2GB (or 1GB) Ext4 partition, and a large Btrfs partition. Bazzite's installer configures the drive like this in most cases.

What happens next depends on whether the ESP is still there.

!!! warning
    This guide mainly concerns dealing with the ESP. It is *not impossible* that in some cases the boot partition may also be broken in some way. The following method is only tested with a missing ESP and an intact boot partition.

If you see the ESP, try running the **Bazzite Bootloader Restoration Tool** shipped with the live image. If it doesn't work, skip to the [manual steps](#manually-recreating-the-boot-files).

If the ESP is missing, keep reading.

## Recreating the ESP

In the most common case, the partition is deleted from the partition table, usually from a slip of hand. The files themselves may or may not still be there, but it shouldn't hurt to try some simplistic recovery steps.

!!! warning
    The commands below are written against the simplest disk setup of Bazzite, that is, a default installation without dualbooting or manual configuration, which would look like this with the ESP missing:
    
    ![](../../img/esp_missing.png)

    `/dev/vdb` should be changed to match your device. If your setup is more complicated, then change the parameters of the rescue command so that the beginning and the end are in the correct area around the deleted partition. `parted` allows for some leeway on both sides.

In the live system, run the following command, substituting `/dev/vdb` with the device path as required. When it asks for confirmation, press <key>Y</key> and <key>Enter</key>.

!!! note
    - The path should be on the disk rather than the partitions on it, that is, `/dev/vdb` rather than `/dev/vdb1`. The Disks app should display it on the title bar.
    - The note regarding `/etc/fstab` can be ignored here.

```console
$ sudo parted /dev/vdb rescue 0 630MB
Information: A fat32 primary partition was found at 1049kB -> 630MB.  Do you want to add it to the partition table?
Yes/No/Cancel? y
Information: You may need to update /etc/fstab.
```

### If the partition is recovered successfully

Update the flags on the partition so that it can be recognized as a proper ESP.
```console
$ sudo parted /dev/vdb set 1 boot on
Information: You may need to update /etc/fstab.
$ sudo parted /dev/vdb set 1 esp on
Information: You may need to update /etc/fstab.
$ sudo parted /dev/vdb set 1 msftdata off
Information: You may need to update /etc/fstab.
```

This recovery process usually retains most data prior to deletion, as well as the partition UUID, so it might be helpful to rerun **Bazzite Bootloader Restoration Tool** afterwards to clean up the loose bits.

### If recovery errors out or couldn't find the partition

You will need to manually recreate the ESP.

In the Disks app, select the free space, and choose the <key>+</key> sign below it. Retain the default size, and choose "For use with all systems and devices (FAT)" for Type.

!!! note
    In my testing, Disks may error out with a "Timed out waiting for object" error. If that happens, delete the created partition with the red <key>X</key> button in the bottom right and recreate it. this time choosing type "Other" and "No Filesystem" in the next page. Afterwards, manually format the partition with `mkfs.vfat -F 32 /dev/vdb1`, substituting the device path as necessary.

Once you have the partition, run the same three commands as [the last section](#if-the-partition-is-recovered-successfully) to mark the new partition as an ESP.

### Updating fstab

Unlike recovery, the formatting process **will** always change the UUID of the ESP, which the installed system refers to on boot. To update it:

1. Mount the main partition of the system, that is, the big Btrfs one.
2. Navigate to the `root/ostree/default/deploy` directory underneath, which should have two folders ending in `.0` and `.1`, and possibly more if you have pinned deployments.
3. Open the `etc/fstab` underneath that folder in a text editor, which should have lines like this:
```
UUID=4ba70b75-098c-4d98-91b2-80d9588968cb / btrfs subvol=root,compress=zstd:1 0 0
UUID=5678e541-96fc-4bfe-95fe-48cc76f2ca0b /boot ext4 defaults 1 2
UUID=9C61-D7B5 /boot/efi vfat umask=0077,shortname=winnt 0 2
```
4. Run `lsblk -f /dev/vdb` and compare the corresponding UUIDs.
```console
$ lsblk -f /dev/vdb
NAME   FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
vdb                                                                           
├─vdb1 vfat   FAT32       369A-E141                                           
├─vdb2 ext4   1.0         5678e541-96fc-4bfe-95fe-48cc76f2ca0b    
└─vdb3 btrfs              4ba70b75-098c-4d98-91b2-80d9588968cb
```
Note that the UUID for `/boot/efi` and `/dev/vdb1` is mismatched. `/dev/vdb2` would correspond to `/boot`, and `/dev/vdb3` to `/` respectively. Change entries in fstab as needed.

### Manually recreating the boot files

!!! note
    The FAT filesystem is case insensitive, so the case does not matter here.
    
1. Mount the ESP by choosing <key>▶</key>, and click on the blue link to open the drive in the file manager.

2. From there, navigate to the `EFI` folder and check its contents.
![](../../img/esp_present.png)

3. In the above screenshot, the absence of the `Fedora` folder means Bazzite's bootloader is missing. In some other cases (especially if Windows is involved), the folder will exist but is empty.
  
4. Look for the following files from within `EFI`:
  - In `Boot`: `bootx64.efi`
  - In `Fedora`: `shimx64.efi` and `grubx64.efi`

These are the main files required for booting. The firmware loads either `Fedora/shimx64.efi` or `Boot/bootx64.efi`, which carries out the necessary checks for secure boot, and then hands over to `Fedora/grubx64.efi`, which loads GRUB.

5. Verify that the files are correct.
  - Take note of the path of the mount, which can be found in the address bar of the file manager. With the above steps it should look like `/run/media/liveuser/[something]/EFI`.
    - Alternatively, unmount from the Disks app and manually remount to a shorter path, like `sudo mount /dev/vdb1 /mnt`. Change all references below of `/run/media/liveuser/[something]` to `/mnt` in this case.
  - If both `Fedora/shimx64.efi` and `Boot/bootx64.efi` are present, then check if they are identical:
    - `sha256sum /run/media/liveuser/[something]/EFI/Fedora/shimx64.efi /run/media/liveuser/[something]/EFI/Boot/bootx64.efi`
    - The output should look like:
    ```console
    $ sha256sum /run/media/liveuser/xxx/EFI/Fedora/shimx64.efi /run/media/liveuser/xxx/EFI/Boot/bootx64.efi
    351e131d3c4a636704e9cae7d1296baf8a05beca9922cfebbfa48933c9bf1ad3  /run/media/liveuser/xxx/EFI/Fedora/shimx64.efi
    351e131d3c4a636704e9cae7d1296baf8a05beca9922cfebbfa48933c9bf1ad3  /run/media/liveuser/xxx/EFI/Boot/bootx64.efi
    ```
    - The exact value does not matter, only whether the two are identical.
      - If yes - shim is working correctly, and the boot issue is either on GRUB or somewhere else entirely.
      - If no - the firmware may be failing to find shim. If you have a Windows dualboot and the ESP has the `Microsoft` folder like the screenshot above, then it is possible that Windows overwrote Bazzite's bootloader, presumably during an update. One way or another, you will need to regenerate the ESP files in this case.
      
6. Recreate the EFI files as needed.
  - Bazzite uses the same files as Fedora, so you can download them directly from Fedora's repos. In a terminal:
    - `dnf download grub2-efi-x64` for `grubx64.efi`
    - `dnf download shim-x64` for `bootx64.efi` and `shimx64.efi`
  - Run `rpm2archive grub2-efi-x64*.rpm | tar xz` and/or `rpm2archive shim-x64*.rpm | tar xz` in terminal depending on which package you need. You can also unpack them directly from the file manager if possible.
  - Copy the three EFI files to the intended place under the `/run/media/...` path.
  - Create a `grub.cfg` file in the `Fedora` folder under the `/run/media/...` path, and write the following contents.
  ```
  search --no-floppy --root-dev-only --fs-uuid --set=dev xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
  set prefix=($dev)/grub2
  export $prefix
  configfile $prefix/grub.cfg
  ```
  Replace the UUID (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` here) with that of the second, 1-or-2-GB, Ext4 partition.

7. If [the boot entry is gone from `efibootmgr` output](#in-terminal), recreate it as well.
  - Run the following in terminal, substituting `/dev/vdb` with the correct device path:
```sh
sudo efibootmgr create --disk /dev/vdb --part 1 --label "Bazzite" --loader "\EFI\fedora\shimx64.efi"
```

8. Reboot without the live USB.
  - If necessary, use the firmware menu to choose Bazzite as the boot option.
  - If it goes back directly into Bazzite, all is good.
  - If it lands in a `grub>` prompt, refer to [the next section](#recover-from-grub-misconfiguration).
  - If it lands in the emergency shell, refer to [the next next section](#recover-from-emergency-shell).

## Recover from GRUB misconfiguration

If GRUB is successfully loaded but given an invalid configuration, then you will most likely end up in a GRUB shell. For Bazzite, the initial config file is the aforementioned `grub.cfg` in the `Fedora` folder, which points the bootloader to the main boot partition, which has the next stage config file that sets up the proper GRUB menu.

To force through a one-time boot, do the following from within GRUB shell.

1. Locate the main boot partition. For Bazzite, it is usually a 1 or 2 GB parition, which GRUB reports as an ext2 filesystem.
  - Start with the `ls` command, which shows all the partitions on disk.
```console
grub> ls
(memdisk) (proc) (hd0) (hd0,gpt3) (hd0,gpt2) (hd0,gpt1)
```
  - Running `ls` on each partition itself should state the filesystem. 
```console
grub> ls (hd0,gpt2)
(hd0,gpt2): Filesystem is ext2.
```
  - Adding a `/` at the end shows the contents within the partition, if the filesystem is supported. The partition we are looking for should have a `grub2` folder.
```console
grub> ls (hd0,gpt2)/
./ ../ lost+found/ efi/ [omitted] grub2/ [omitted]
```
2. Point GRUB to the partition.
  In *normal* operations, GRUB uses `root` and `prefix` to refer to the boot partition and the corresponding `grub2` folder within, so we set these two variables to the correct values. After that, we instruct GRUB to return to normal operations.
```console
grub> set root=(hd0,gpt2)
grub> set prefix=(hd0,gpt2)/grub2
grub> insmod normal
grub> normal
```
  Substitute both references to `(hd0,gpt2)` with the partition name you found above.

## Recover from emergency shell

In some cases, GRUB manages to boot the system, but then drops you to an [emergency shell](/Advanced/rescue-and-emergency-mode.md).

This could happen if the ESP is recreated with a different UUID. In this case, the boot process goes all the way to the system, but the system expects to mount the ESP using the old UUID, which fails since it is no longer available.

Refer to [this previous section](#updating-fstab) for the solution.
