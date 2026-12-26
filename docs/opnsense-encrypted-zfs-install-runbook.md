# Encrypted OPNsense install runbook

_Last updated: December 26, 2026_

The normal OPNsense 26.7 USB installer can do this. The encryption settings are under **Other Modes >> → Auto (ZFS)**, not under the default **Install (ZFS)** option.

This runbook covers two Dell R320 servers, each with a PERC H710 in IT mode (UEFI boot ROM included), four 3 TB SAS disks and no iDRAC. Do the secondary from start to finish before you touch the primary.

**What you end up with on each server**

- OPNsense on a ZFS mirror across two disks. The other two disks stay unused as spares.
- Both ZFS partitions encrypted with GELI (AES-XTS, 256-bit), and swap encrypted with a throwaway key.
- A passphrase prompt at the console on every boot. After a power cut, the server waits there until someone types it.

The small EFI boot partition on each disk is not encrypted, because the server has to read it before you can unlock anything.

**This was written from the source code and documentation, not from a test on an R320.** Every step that could behave differently on your hardware has a check beside it. If a check fails, stop there.

## Phase 0: Prepare

- [ ] Copy anything you need off all four disks. The two you select are erased.
- [ ] If OPNsense already runs on the server, download its configuration from **System → Configuration → Backups** and store it off the server.
- [ ] Choose a long passphrase using plain US-keyboard characters. The boot prompt uses a US layout. Without the passphrase, the data cannot be recovered.
- [ ] Store the passphrase somewhere you can read with no internet and both firewalls down.
- [ ] Have a monitor, a USB keyboard, a USB stick of 4 GB or more, and a laptop with an Ethernet port.

### Download and check the image

Get the **amd64 / vga** image from the [OPNsense download page](https://opnsense.org/download/). The file is `OPNsense-26.7-vga-amd64.img.bz2`. Later 26.7.x fixes are installed as updates in Phase 6.

```
openssl sha256 OPNsense-26.7-vga-amd64.img.bz2
```

**Check:** the result matches the [26.7 release announcement](https://github.com/opnsense/changelog/blob/master/community/26.7/26.7):

```
d975ed876e0650f6a5bf30b2e97218c5eaa370bef6597b19f43e22c1b950d3fc
```

### Write the USB stick

On Linux, find the stick with `lsblk`, then replace `sdX` with its name. This erases the stick, so check the name twice.

```
bunzip2 OPNsense-26.7-vga-amd64.img.bz2
sudo dd if=OPNsense-26.7-vga-amd64.img of=/dev/sdX bs=4M status=progress conv=fsync
```

On Windows, unpack the file with 7-Zip and write the `.img` with Rufus. On macOS, use balenaEtcher.

## Phase 1: BIOS and hardware checks

**Unplug every network cable first.** The live USB system uses 192.168.1.1 and hands out addresses over DHCP, which can disrupt your home network.

### BIOS

Power on and press **F2** for System Setup, then open **System BIOS**.

| Screen | Setting | Value |
| --- | --- | --- |
| Boot Settings | Boot Mode | UEFI |
| System Security | AC Power Recovery | Last (the default) or On |
| System Security | UEFI Variable Access | Standard, so Phase 3 can add the boot entries in the right order |

Save and restart. Press **F11** for the boot manager and choose the USB stick from the UEFI entries.

### Start the live system

1. Let it boot. Ignore the prompt **Press any key to start the configuration importer** unless you are restoring a configuration (see Phase 5).
2. Log in as `root` with password `opnsense`.
3. Choose **8) Shell**.

### Read-only checks

```
sysctl machdep.bootmethod
mpsutil show adapter
camcontrol devlist
geom disk list | grep -E 'Geom name|Mediasize|Sectorsize|descr|ident'
dmesg | grep -i aesni
gmirror status
```

| Check | Expected | If not |
| --- | --- | --- |
| Boot method | `UEFI` | Fix Boot Mode, then boot the USB stick from its UEFI entry |
| Controller firmware | `20.00.07.00` | Compare with the guide you flashed from before going further |
| Disks | All four SAS disks listed individually | Reseat the disks and check the controller |
| Sector size | 512 or 4096 | 520 means the disk must be reformatted to 512 first |
| AES-NI | A line mentioning `aesni` | Encryption still works, but slower |
| Old swap mirror | No mirror listed | From an earlier attempt: run `gmirror destroy swap` |

Write down the `da` name, bay and serial number (`ident`) of the two disks you will use. The USB stick is also a `da` device, so identify it by its size. This runbook calls the two disks `da0` and `da1`; use your own names.

Record them in the [disk inventory](https://github.com/justingarfield/home-operations-private/blob/main/docs/opnsense-server-disk-inventory.md), which is kept in a separate private repository.

Type `exit`, then choose **0) Logout**.

## Phase 2: Installer, screen by screen

Log in as `installer` with password `opnsense`. If you imported a configuration, use its root password.

### Opening screens

| Screen | Choose |
| --- | --- |
| Keymap | Continue with the default US keymap, so the passphrase you type now matches the boot prompt |
| OPNsense 26.7 task menu | **Other Modes >>**. Do not choose **Install (ZFS)**; it never offers encryption |
| Select Task | **Auto (ZFS)** |

### ZFS Configuration

Work through the menu in this order, and leave **>>> Install** until last.

| Menu item | Set to | How |
| --- | --- | --- |
| T Pool Type/Disks | mirror: 2 disks | Choose **mirror**, then mark your two disks with Space. Leave the spares and the USB stick unmarked |
| N Pool Name | `zroot` | Leave as is |
| 4 Force 4K Sectors? | YES | Leave as is |
| E Encrypt Disks? | **YES** | Press Enter to switch it on |
| P Partition Scheme | **GPT (UEFI)** | It starts at GPT (BIOS+UEFI). Press Enter until it reads GPT (UEFI), four times |
| S Swap Size | `8g` | OPNsense's own ZFS default; the size is per disk |
| M Mirror Swap? | **YES** | Swap then survives a disk failure and does not depend on disk names |
| W Encrypt Swap? | **YES** | Press Enter to switch it on |
| O ZFS Pool Options | Unchanged | Leave as is |

**Check:** read the whole menu again before going on. Both encryption lines must say YES.

### Install

1. Select **>>> Install**.
2. **Last Chance!** lists the disks to be erased. **Check:** it shows exactly your two disks. Choose **YES**.
3. Enter the encryption passphrase twice. **If no passphrase is requested, encryption is off:** cancel and start this phase again.
4. Wait while the installer sets up encryption and copies the system.
5. At **Final Configuration**, choose **Root Password** and set a new one. This is separate from the encryption passphrase.
6. Choose **Complete Install**, then **Halt now**.
7. When the server is off, remove the USB stick.

## Phase 3: First boot and encryption checks

1. Power on. If the server does not start from its disks, press **F11** and choose a hard disk from the UEFI entries. If none works, go to **The server does not boot from its disks** under Recovery.
2. At **GELI Passphrase for …**, type the passphrase. Nothing appears as you type. You should be asked once, because the loader tries the same passphrase on the second disk. A second prompt is harmless.
3. Log in as `root` with your new password and choose **8) Shell**.

### Confirm encryption

```
sysctl machdep.bootmethod
geli status
geli list | grep -E 'Geom name|EncryptionAlgorithm|KeyLength|Crypto|Flags'
zpool status zroot
gmirror status
swapinfo
cat /etc/fstab
```

| Command | Expected |
| --- | --- |
| `geli status` | `da0p3.eli`, `da1p3.eli` and `mirror/swap.eli`, all ACTIVE |
| `geli list` | AES-XTS and 256 for the two `p3.eli` devices; `accelerated software` if AES-NI is in use |
| `zpool status` | ONLINE, one mirror, both members ending in `.eli` |
| `gmirror status` | `mirror/swap` COMPLETE |
| `swapinfo` | `/dev/mirror/swap.eli` |
| `/etc/fstab` | `/dev/gpt/efiboot0` on `/boot/efi`, and `/dev/mirror/swap.eli` as swap |

If a pool member does not end in `.eli`, that disk is not encrypted. Reinstall from Phase 2.

### Make both disks bootable

The installer copies the boot loader to both disks, but in this mode it does not register either one with the server's firmware. Add both entries yourself:

```
mount | grep /boot/efi || mount -t msdosfs /dev/gpt/efiboot0 /boot/efi
mkdir -p /tmp/esp1
mount -t msdosfs /dev/gpt/efiboot1 /tmp/esp1
ls /boot/efi/efi/freebsd /boot/efi/efi/boot /tmp/esp1/efi/freebsd /tmp/esp1/efi/boot
efibootmgr -a -c -l /tmp/esp1/efi/freebsd/loader.efi -L OPNsense-disk1
efibootmgr -a -c -l /boot/efi/efi/freebsd/loader.efi -L OPNsense-disk0
efibootmgr -v
umount /tmp/esp1
```

**Check:** `ls` shows `loader.efi` and `bootx64.efi` on both disks. `efibootmgr` shows two active entries (marked `*`) on different partitions, with `OPNsense-disk0` first.

### Back up the encryption headers

If a header is damaged, that disk cannot be unlocked even with the passphrase.

```
geli backup da0p3 /root/da0p3.eli
geli backup da1p3 /root/da1p3.eli
```

Copy both files off the server, for example to a FAT-formatted USB stick, and label them with the server name and disk serial numbers. Treat them as sensitive: a header plus the passphrase it was made with unlocks the disk.

## Phase 4: Test each disk alone

Do this before you configure anything, while a reinstall costs nothing.

1. Shut down with **5) Power off system**. Pull the second disk (`OPNsense-disk1`).
2. Power on and enter the passphrase. **Check:** OPNsense reaches the console menu, and `zpool status` shows the pool DEGRADED but working.
3. Shut down, put the disk back, and power on.
4. Wait for both mirrors to finish resyncing:

   ```
   zpool status zroot
   gmirror status
   ```

   **Check:** the pool is ONLINE with resilvering finished, and the swap mirror is COMPLETE. If it reports an unrecoverable error, follow the section below first. **Never pull the other disk before this.**
5. Repeat steps 1 to 4 with the first disk (`OPNsense-disk0`). Expect mount errors for `/boot/efi` during that boot; OPNsense retries and carries on.
6. Run `efibootmgr -v` again. If the firmware dropped an entry while its disk was out, add it back with the Phase 3 commands.
7. Run `zpool status zroot` one last time. If it shows errors after the second disk test, follow the section below for that disk too.

If the server boots from one disk but not the other, fix that now using Recovery.

### If zpool status reports an unrecoverable error

After a disk goes back in, the pool can be ONLINE but still show this message, with a small number in the CKSUM column for that disk:

> One or more devices has experienced an unrecoverable error. An attempt was made to correct the error. Applications are unaffected.

This is usually left over from the test. The disk missed everything written while it was out, and ZFS corrected the mismatched blocks from the other disk. **Do not pull the other disk until a scrub comes back clean**, because it may hold the only good copy.

Clear the count, then have ZFS re-read everything on both disks. Replace `da1` with the disk that shows the errors:

```
zpool clear zroot
zpool scrub -w zroot
zpool status -v zroot
dmesg | grep -E 'da1|mps0'
```

The scrub command waits until the scrub has finished.

| Result | What to do |
| --- | --- |
| All counts zero, `repaired 0B` and `No known data errors` | Carry on with the next step |
| A small amount repaired, or CKSUM above zero | Clear and scrub once more. Carry on if the second scrub is clean |
| Errors again on the second scrub, or any READ or WRITE errors | Stop. Suspect the disk, its slot or the cabling, and do not pull the other disk |

In the `dmesg` output, lines describing the disk being detected are normal. Look for `MEDIUM ERROR`, `timeout` or `CAM status`.

## Phase 5: Configure OPNsense

### New configuration

1. At the console, choose **1) Assign interfaces**. Answer the LAGG and VLAN questions, then enter the WAN port, the LAN port and any others. Use `a` to detect a port by plugging in its cable.
2. If 192.168.1.1 clashes with your network, choose **2) Set interface IP address** and give LAN a free address. While the old firewall is running, leave DHCP off on this server's LAN.
3. Connect the laptop directly to the LAN port and open `https://192.168.1.1`, or the address you set. The certificate warning is expected.
4. Log in as `root` and complete the setup wizard.
5. Connect WAN last.

### Restoring an existing configuration

Use **System → Configuration → Backups → Restore** in the web interface. If the network ports have different names from the old hardware, reassign them at the console afterwards.

You can also import during installation: put the unencrypted backup on a FAT32 USB stick as `/conf/config.xml`, press a key at the importer prompt in Phase 1, and enter that stick's device name.

**Do not connect a server running a copy of the other firewall's configuration to the same network.** Both would claim the same addresses.

### Before you move on

- [ ] Internet access works from the laptop.
- [ ] Download a configuration backup with encryption turned on, and store it off the server.

## Phase 6: Update, cold start, then the primary

### Update

1. In **System → Snapshots**, create a snapshot named `before-update`.
2. Run **12) Update from console**, or use **System → Firmware**. Someone must be at the console to enter the passphrase after the restart.
3. **Check:** repeat **Confirm encryption** from Phase 3. OPNsense rewrites `/boot/loader.conf`, but its kernel has GELI built in, so unlocking should keep working.

OPNsense's updater does not touch the EFI partitions. After an update that includes a new base system, refresh the boot loader on both disks:

```
mount | grep /boot/efi || mount -t msdosfs /dev/gpt/efiboot0 /boot/efi
mkdir -p /tmp/esp1
mount -t msdosfs /dev/gpt/efiboot1 /tmp/esp1
for d in /boot/efi /tmp/esp1; do
  cp /boot/loader.efi $d/efi/freebsd/loader.efi
  cp /boot/loader.efi $d/efi/boot/bootx64.efi
done
umount /tmp/esp1
```

Restart once afterwards to confirm that it still unlocks.

### Cold start

1. Shut down, unplug the power for a minute, then reconnect it.
2. **Check:** the server powers on, or you know that it needs the button. It must stop at the passphrase prompt, then boot fully once unlocked.

### Acceptance list for the secondary

- [ ] Both pool members end in `.eli`, and swap is `mirror/swap.eli`.
- [ ] It boots from each disk alone.
- [ ] It survived an update and a cold start.
- [ ] Passphrase, encryption headers and configuration backup are stored off the server.

### Primary

Put the secondary into service so that it keeps you online. Then repeat Phases 0 to 6 on the primary, saving its configuration first.

### High availability

With both servers accepted, follow OPNsense's [CARP guide](https://docs.opnsense.org/manual/how-tos/carp.html). In order: matching interface assignments, a dedicated pfSync link, firewall rules for CARP, virtual IPs on WAN and LAN, outbound NAT to the WAN virtual IP, DHCP, then **System → High Availability → Settings**. Set configuration sync on the primary only.

The guide's design uses three WAN addresses: one per firewall and one shared. If your internet provider gives you only one, settle the WAN design before starting.

## Recovery

### The server does not boot from its disks

Boot the OPNsense USB stick, log in as `root`, choose **8) Shell**, and register both boot loaders again:

```
mkdir -p /tmp/esp0 /tmp/esp1
mount -t msdosfs /dev/gpt/efiboot0 /tmp/esp0
mount -t msdosfs /dev/gpt/efiboot1 /tmp/esp1
efibootmgr -a -c -l /tmp/esp1/efi/freebsd/loader.efi -L OPNsense-disk1
efibootmgr -a -c -l /tmp/esp0/efi/freebsd/loader.efi -L OPNsense-disk0
efibootmgr -v
```

If the disks never appear under **F11** either, the H710's UEFI boot ROM is the first thing to check.

### Reach the encrypted system from the USB stick

```
geli attach da0p3
geli attach da1p3
zpool import -fNR /tmp/rescue zroot
mkdir -p /tmp/rescue
mount -t zfs zroot/ROOT/default /tmp/rescue
```

The configuration is at `/tmp/rescue/conf/config.xml`. When finished, run `umount /tmp/rescue` and `zpool export zroot`. If you have activated a snapshot, `zfs list -r zroot/ROOT` shows the name to mount instead of `default`.

### A bad update

At the loader menu, pick the earlier boot environment, or activate the snapshot in **System → Snapshots** and restart.

### Replace a failed disk

This example replaces the second disk, and the new one appears as `da1`. **Confirm the name and serial number first: these commands erase it.** For the first disk, use the labels `efiboot0`, `swap0` and `zfs0`.

```
zpool status zroot
geom disk list da1
gpart destroy -F da1
gpart create -s gpt da1
gpart add -a 4k -l efiboot1 -t efi -s 260M da1
gpart add -a 1m -l swap1 -t freebsd-swap -s 8g da1
gpart add -a 1m -l zfs1 -t freebsd-zfs da1
newfs_msdos -F 32 -c 1 /dev/gpt/efiboot1
geli init -bg -e AES-XTS -l 256 -s 4096 da1p3
geli attach da1p3
zpool replace zroot OLD_MEMBER da1p3.eli
gmirror forget swap
gmirror insert swap da1p2
```

- A blank disk makes `gpart destroy` report an error, which you can ignore.
- At `geli init`, use the **same passphrase** as the other disk, so one entry unlocks both.
- `OLD_MEMBER` is the name or long number of the missing disk in `zpool status`.

Then put the boot loader on it, and register it:

```
mkdir -p /tmp/esp1
mount -t msdosfs /dev/gpt/efiboot1 /tmp/esp1
mkdir -p /tmp/esp1/efi/freebsd /tmp/esp1/efi/boot
cp /boot/loader.efi /tmp/esp1/efi/freebsd/loader.efi
cp /boot/loader.efi /tmp/esp1/efi/boot/bootx64.efi
efibootmgr -a -c -l /tmp/esp1/efi/freebsd/loader.efi -L OPNsense-disk1
umount /tmp/esp1
geli backup da1p3 /root/da1p3.eli
```

Wait for `zpool status` to show the pool ONLINE, copy the new header off the server, then repeat Phase 4.

### Restore a damaged encryption header

With the correct disk and its own backup file, run `geli restore da1p3.eli da1p3`, using your file's path as the first name. Never restore one disk's header to another.

## Fallback: install through FreeBSD

Use this only if **Auto (ZFS)** fails in the OPNsense installer on your hardware.

1. Write the **FreeBSD 15.1-RELEASE amd64 memstick** image to USB, after checking it against the [signed checksums](https://www.freebsd.org/releases/15.1R/signatures/).
2. Boot it in UEFI mode with one network port connected to the internet. Choose **Install**, the default keymap and a hostname.
3. At **Select Installation Type**, choose **Distribution Sets**. Clear every optional component.
4. At **Partitioning**, choose **Auto (ZFS)** and use the same settings as Phase 2.
5. Set a root password, then choose **Auto** for the connected network port.
6. At the services screen, clear everything, including `sshd`. These settings remain after the conversion. Skip hardening, firmware and extra users.
7. Finish, restart, unlock, and log in as `root`. Then run:

   ```
   freebsd-version
   geli status
   fetch https://raw.githubusercontent.com/opnsense/update/master/src/bootstrap/opnsense-bootstrap.sh.in
   sh ./opnsense-bootstrap.sh.in -r 26.7
   ```
8. Answer `y`. The script replaces FreeBSD with OPNsense and restarts by itself.
9. Unlock, log in as `root` with `opnsense`, change that password straight away with **3) Reset the root password**, and continue from Phase 3.

## What has not been tested

Check these on the secondary before touching the primary:

- The whole encrypted route on an R320 with a flashed H710.
- That the 26.7 USB image contains the same installer code as the current source. The menu names in Phase 2 will show this straight away.
- Whether this server's firmware keeps both boot entries when a disk is missing.
- Whether the passphrase is requested once or twice.

The BIOS steps match Dell's R320 manual (Rev. A05, November 2013), except UEFI Variable Access. That option wasn't in the part of the manual that could be read, so its description comes from Dell's newer R440 BIOS guide. The 520-byte sector advice is general knowledge about used SAS disks.

## Sources

- [OPNsense installer source](https://github.com/opnsense/installer): menus, and the difference between Install (ZFS) and Auto (ZFS)
- [FreeBSD ZFS installer source, as used by OPNsense 26.7](https://github.com/opnsense/src/blob/stable/26.7/usr.sbin/bsdinstall/scripts/zfsboot): encryption, partition and swap settings. It is identical to FreeBSD 15.1's
- [Boot loader setup source](https://github.com/opnsense/src/blob/stable/26.7/usr.sbin/bsdinstall/scripts/bootconfig)
- [OPNsense 26.7 kernel configuration](https://github.com/opnsense/tools/blob/master/config/26.7/SMP): GELI and swap mirroring built in
- [OPNsense updater and bootstrap source](https://github.com/opnsense/update)
- [OPNsense install guide](https://docs.opnsense.org/manual/install.html) and [26.7 release notes](https://docs.opnsense.org/releases/CE_26.7.html)
- [H710 D1 flashing guide](https://git.lipovcan.cz/Upstream/lab-docu/src/commit/d5967d338b344cd50ec4041e04183d6a14c724e6/docs/H710-D1.md): firmware 20.00.07.00 and the UEFI ROM
- [Dell R320 manual](https://dl.dell.com/topicspdf/poweredge-r320_owners-manual_en-us.pdf) and [Dell R440 BIOS guide](https://onlineimages.techmikeny.com/CTOPDF/Dell_PowerEdge_R440_BIOS_and_UEFI_Reference_Guide.pdf)
