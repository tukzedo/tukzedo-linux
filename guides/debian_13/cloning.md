<!-- markdownlint-disable MD007 -- Unordered list indentation -->
<!-- markdownlint-disable MD010 -- No hard tabs -->
<!-- markdownlint-disable MD033 -- No inline html -->
<!-- markdownlint-disable MD041 -- First line in a file should be a top-level heading -->
<div align="center">

![License: GPL v2](https://img.shields.io/badge/License-GPLv2-blue.svg)
![Lifecycle: Alpha](https://img.shields.io/badge/Lifecycle-Alpha-orange)
![Support](https://img.shields.io/badge/Support-Maintained-brightgreen)

</div>
<!--
[![!#/bin/bash](https://img.shields.io/badge/-%23!%2Fbin%2Fbash-1f425f.svg?logo=gnu-bash)](https://www.gnu.org/software/bash/)
![License: GPL v2](https://img.shields.io/badge/License-GPLv2-blue.svg)
![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)
![Lifecycle: Alpha](https://img.shields.io/badge/Lifecycle-Alpha-orange)
![Lifecycle: Beta](https://img.shields.io/badge/Lifecycle-Beta-yellow)
![Lifecycle: RC](https://img.shields.io/badge/Lifecycle-RC-blue)
![Lifecycle: Stable](https://img.shields.io/badge/Lifecycle-Stable-brightgreen)
![Lifecycle: Deprecated](https://img.shields.io/badge/Lifecycle-Deprecated-red)
![Status: Deprecated](https://img.shields.io/badge/Status-Deprecated-orange)
![Status: Archived](https://img.shields.io/badge/Status-Archived-lightgrey)
![Lifecycle: EOL](https://img.shields.io/badge/Lifecycle-EOL-lightgrey)
![Coverage](https://img.shields.io/badge/Coverage-25%25-red)
![Coverage](https://img.shields.io/badge/Coverage-50%25-orange)
![Coverage](https://img.shields.io/badge/Coverage-75%25-yellow)
![Coverage](https://img.shields.io/badge/Coverage-90%25-brightgreen)
![Status: Passing](https://img.shields.io/badge/Status-Passing-brightgreen)
![Status: Failing](https://img.shields.io/badge/Status-Failing-red)
-->

# How to clone an existing Tukzedo Linux installation on Debian Trixie

This how-to walks you through how to clone an existing Tukzedo Linux installation on Debian Trixie.

<!-- TOC ignore:true -->
## Table of contents

<!-- TOC -->

- [Introduction](#introduction)
- [Warnings - and solutions](#warnings---and-solutions)
- [Cloning steps](#cloning-steps)
	- [Prepare](#prepare)
		- [Map out your landscape](#map-out-your-landscape)
		- [Set up a recovery environment to work in](#set-up-a-recovery-environment-to-work-in)
	- [Get going](#get-going)
	- [Clone offline from a VM host](#clone-offline-from-a-vm-host)
		- [Older and newer layouts](#older-and-newer-layouts)
		- [Variables](#variables)
		- [Copy the image](#copy-the-image)
		- [GPT and ESP](#gpt-and-esp)
		- [LUKS keyslots and a new volume key](#luks-keyslots-and-a-new-volume-key)
		- [LVM](#lvm)
		- [ZFS](#zfs)
		- [Files in the mounted tree](#files-in-the-mounted-tree)
		- [Dracut modules](#dracut-modules)
		- [SSH host keys](#ssh-host-keys)
		- [Chroot](#chroot)
		- [Secure Boot rekey](#secure-boot-rekey)
		- [Leftover identifier grep](#leftover-identifier-grep)
		- [Teardown before the first boot](#teardown-before-the-first-boot)
		- [The VM](#the-vm)
		- [First boot checks](#first-boot-checks)
		- [Test both disks in one system](#test-both-disks-in-one-system)
		- [Run the clone on Hyper-V](#run-the-clone-on-hyper-v)
	- [Remaining steps to expand on and format better](#remaining-steps-to-expand-on-and-format-better)
- [Document history](#document-history)
- [Copyright and license](#copyright-and-license)

<!-- /TOC -->

## Introduction

Unless you are running a very basic system that has no full-drive encryption, no data checksumming, no auto-snapshot capability, or other modern OS/filesystem features - then gone are the good 'ol days of Linux when you could just do a quick `dd` to copy a drive with a good setup, to another. Now it's more complicated - and not just for Tukzedo Linux - by things like:

- __Luks volume IDs__: Not changing these can result in catastrophic data loss, because if a single host computer has two full-disk encrypted containers with the same Luks ID, then no matter which bootloader the UEFI is told to boot (e.g. drive 2), the bootloader itself will open the Luks container the matches the ID it is told to open, that it sees first in a device scan. If you have two drives with the same Luks ID (i.e. a cloned system drive), odds are about 50% that you won't be booting into the system you think you are.

- __LVM__: Similar problem to Luks, except the behavior is less well-defined and can lead to corruption. Luks will happily mount whichever it sees first and all is fine (except you may be in the "wrong" OS). But with LVM, it might either refuse to mount, mount the wrong one - and/or make a mess of the bed at any time.

- __ZFS__: By definition pool names must be unique in order to import on the same system, but ZFS is at least a little more graceful in the case of conflicting names. Even after cloning drives, the device will still have different block-level GUIDs, and ZFS allows specifying which disambiguated name+GUID you wish to import. But ZFS is still one of the bigger headaches when it comes to cloning:

	- A byte-for-byte copy has the same pool GUID and vdev GUIDs as the source. `zpool reguid` gives the pool a new GUID, but the vdev GUIDs (`UUID_SUB` in `blkid`) stay the same.

	- Specifying name+GUID at _boot time_ is a different problem than when manually importing an external array. And even then, that would still need to be changed as a post-clone step - so you might as just change the pool name.

	- Much bigger problems result from ZFS's origins at Sun Microsystems, when it was running on hundreds or thousands of LUNs on SAN fabrics, and/or as members of failover clusters. And at the time, import time mattered because Solaris reboots affected enterprise SLAs. So as a result, we have:

		- `/etc/hostid`: This contains a 4-byte binary value, which is also stored in each pool imported. The value stored on the host, and in each pool, must match. If they don't, ZFS will refuse to import the pool.

			- The original intention of this ID was (and is) to avoid problems in clustered failover scenarios. In such a scenario, multiple hosts may be able to simultaneously see the same array, but the ZFS executables on all machines will only allow one machine to import at a time. It does this by storing the host id of whichever host imported it, in the pool itself.

			- This ID is stored in a file on the root filesystem, under `/etc/`. Which, in the case of ZFS as a root filesystem is _in_ the pool itself. (In other words, in that case it's pointless as designed, and just makes life harder for initial system setup in a `chroot` environment, and cloning.)

			- The `-f` flag for `zpool import` can override this behavior. Also if the pool has been cleanly exported with `zpool export`, it can then be imported to another host without complaint.

		- `/etc/zfs/zpool.cache` further complicates cloning (and initial installation as a root filesystem). ZFS uses this file to store pool configuration. It's a "cache" in the sense of it being static configuration from the last boot, so that ZFS doesn't have to spend time scanning disks to reconstruct a potentially complex array configuration, as Btrfs does. It's a pool property that can be disabled, but it's ephemeral and resets on the next reboot. The problem with it is:

			- As mentioned previously, this used to make some sense for meeting reboot SLAs in massive SAN environments. But most Linux ZFS users are on local storage, local NVMe and SATA HDD inventories are small and scan almost instantly, and even SAN environments have better and faster device enumeration now.

		- These issues may persist in spite of not making much sense for modern ZFS systems (and wreaking havoc for "boot on ZFS" projects such as this one), because OpenZFS is conservative about changing behavior that "works" - the cache does work when nothing goes wrong. Furthermore Oracle has little incentive to change Solaris ZFS behavior, and OpenZFS historically shadowed Oracle decisions.

- __Btrfs__: Btrfs imports devices only one way - arguably more robustly and reliably than ZFS: by scanning for `fsid` and `devid`s written to the superblock of every device. It survives moving and other hardware changes like ZFS's `/dev/disk/by-partlabel`, but harder to accidentally change by users. And unlike ZFS it's doesn't offer other import methods (by default no less) that can and do change.

	But this also means the same problems that Luks and LVM suffer from - Btrfs does as well. And like LVM, the behavior of duplicate devices is not well-defined nor predictable.

- __SystemD__: This is a per-host unique ID used by some SystemD services, that exists as a 128-bit hex string in `/etc/machine-id`.

- __Hostname__: This is the easy one, that needs to be changed no matter what system is cloned. It lives in `/etc/hostname` and `/etc/hosts`, and is trivially easy to change.

- __Encryption keys__: While not strictly necessary to avoid name collisions and/or OS corruption, it's a really good idea for security to not have everything using the same Luks and/or ZFS encryption keys. Even if you insist on using the same master password on more than one cloned drive, resetting the keyslots will generate all-new, different encryption keys.

	- Resetting the keyslots doesn't change the volume key that the data is encrypted with. Every keyslot wraps that same key. Only `cryptsetup reencrypt` makes a new one. See [LUKS keyslots and a new volume key](#luks-keyslots-and-a-new-volume-key).

Systems installed directly onto basic filesystems like ext4 present few cloning issues (basically just the last two easiest ones), mostly because ext4 isn't natively capable of supporting multi-device arrays. (At least, not without the help of underlying array managers such as `mdadm`, and then you have the same problems.)

## Warnings - and solutions

- If there is absolutely 0% chance of the cloned device ever being on the same host as the source after cloning, then you can theoretically get away without changing anything other than the hostname and SystemD machine-id. (But if it's going to a different network, guaranteed to never return, you don't even "have" to change those.)

	__But__ the "0% chance" has ways of deceiving us and biting us in the future. For example, if you have a whole network of cloned drives, and one has a problem - you may naturally wish to attach it via USB to another system in order to troubleshoot. (E.g. via `chroot`.) But without having previously gone through these cloning steps, you may soon be troubleshooting _two_ borked systems.

- The cloning process involves non-trivial, potentially breaking system changes. Therefore it's important to do it in a __virtual machine__, even if cloning real hardware. Why:

	- To protect your real host OS and hardware from very easy-to-make catastrophic mistakes.

		- You need to be able to boot into a third system, to clone one system to another. (Because neither source nor target can be running.) So you might as well do so in a VM, booting to an image that you can roll-back or easily recover from a copy, if you accidentally screw it up.

		- It is trivially easy in a terminal to forget which environment you are in (`chroot`? host?), and make changes that break a previously perfectly functioning host or recovery system.

		- The solution is _not_ to "just be more vigilant". That requires a mental tax that should be used for better purposes, and also can and will eventually fail. The real solution is to put in place _layered systems_ that make such mistakes "virtually" impossible - or at least far less likely - for any human to make in the first place.

	- To easily roll-back changes:

		- Ideally you should always do major system changes like this, to a virtual image in raw .img format, on a checksummed auto snapshotting filesystem such as Btrfs or ZFS.

			- Before each virtual reboot, power the VM off instead, and take a manual snapshot.
			- If a change breaks something badly, roll back to a working snapshot.
			- Also have auto-snapshotting enabled as a failsafe.

	- If cloning virtual-to-virtual, the easiest approach is to copy the source `.img` file at the filesystem level. (Especially with `cp --reflink=auto`.)

	- If cloning one physical drive to another physical drive, ideally first clone the source device to a virtual raw .img file and make the changes to that. Then when finished, copy the final .img file to the target device. Extra steps, but inevitably saves time in the end by making inevitable mistakes easy to surgically back out, rather than starting over.

		- Modern `cat`, `dd`, `pv`, or `ddrescue` are all equally good, if hardware in good working order. The real magic is in the way Linux presents block devices under `/dev` to userland tools, not the tools themselves. `dd` provides more options that aren't very relevant anymore on modern fast hardware, and `ddrescue` can do deeper recovery and verification on damaged media. But `cat` does the job exactly just as well as `dd`, while `pv` and especially `ddrescue` provides better status output of progress.

## Cloning steps

### Prepare

#### Map out your landscape

- You're going to need:

	- A recovery environment to initially boot to. This should ideally have persistent storage, not a LiveCD. If you don't have one, now would be a good time to create one. Even a quick-and-dirty install to a virtual image, from a friendly distro LiveCD.

	- A source drive or bootable virtual image file.

	- A target drive and/or virtual image file. ("And/or", because as mentioned before, it can be helpful to first clone to an `.img` file stored on snapshottable host media [e.g. ZFS or Btrfs], then when done, clone _that_ to a real drive.)

- Decide what virtualization product you are going to use, if any. (_Strongly_ encouraged as explained above.)

- Decide what among the three drives involved are going to be real drives used virtually, and what are going to be virtual image drives used virtually. (And what if any will be later made real.)

#### Set up a recovery environment to work in

- This has to be separate from the clone source and target, and one that both of those devices can be connected to.

- As explained why above, try hard to do this in a virtual machine. You might be surprised what few resources are required (e.g. a laptop with 4GB RAM), and/or the age of hardware (e.g. Intel Core Duo) you can do this effectively on; and how easy a virtual machine manager is to install and configure.

- As mentioned before, to save you time and energy, your recovery environment should ideally be a regular persistent Linux OS - i.e. not a LiveCD.

- A good and handy approach (in general) is to maintain a "USB recovery drive": some form of external SSD drive that can be or is connected to USB (anything better than USB 2), and has a full-blown Linux OS installed on it. It doesn't even need to be a "lightweight" distro. (But the fewer complex apps you have installed above and beyond the tools for setup and recovery, the easier it is to maintain long-term over years.)

	- This can also be used to boot and recover real "bare metal" systems. Most mainstream distros like Debian will happily boot back and forth between bare-metal and virtual, without a care in the world, even with proprietary Nvidia drivers for the bare-metal. Others (such as NixOS) may require advanced tweaking to handle the differences, and aren't recommended for a recovery drive.

	- An even better alternative for this purpose, is to user a "recovery _image_" - a virtual drive as an `.img` file, in turn stored on ZFS or Btrfs on your virtualization host - that can be snapshotted and rolled back. This is handy in case you accidentally screw up you recovery image! That's a pickle.

- Attaching real drives to a virtual machine is trivially easy with most VM products. Whether the drives are connected to the real host via USB adapter, or directly to native interfaces such as as NVMe or SATA. (One exception is VirtualBox, and is one of its few weak areas compared to other products. It's possible, just not as easy or robust.) It's easy in:

	- Linux: "Virtual Machine Manager" for KVM/QEMU/Libvirt (your most likely and arguably best solution), or VMware Workstation.
	- Windows: Windows Hyper-V Manager, or VMware Workstation.
	- macOS: UTM, or VMware Fusion

- Attach your recovery drive or image, clone source, and target to the VM. Either via NVMe-to-USB and/or SATA-to-USB adapters, or less ideally directly to native NVMe or SATA buses on your real host hardware. (Either way, ultimately passing through to the VM.)

	- Regardless of the physical attachment method, attach them all to the VM logically by device ID if the VM manager allows it. E.g. as found under `/dev/disk/by-id`, and ideally IDs starting with `wwn-` or `eui.`. These will never change even as other reference identifiers might. Don't attach them as "USB pass-through" devices. You need them to look to the VM like real system drives.

	- The device type in the VM manager can either be "SATA" or "VirtIO". It won't ultimately matter. ("NVMe" will probably also work, but won't help performance, unless it actually is on a real NVMe bus.)

	- Attaching drives to their native interfaces on your host is branded "less ideal" than with USB adapters, because all of the drives are presumably attached to the bare-metal host, only temporarily anyway. Why risk messing up your metal hardware configuration for a temporary operation, when for the purpose of this task, even the original USB3 speed is never a bottleneck (except for the initial full-disk clone). But c'est la vie.

- Configure the VM to boot first into the recovery environment drive or image.

### Get going

- __Boot into your recovery image__.

	- Install prerequisites into your recovery environment (assuming `apt` from here on):

		~~~bash
		sudo apt install git subversion coreutils
		~~~

	- Download the helper scripts you're going to need. (After reviewing them online to make sure they are safe.):

		~~~bash
		cd $(mktemp -d)  &&  git clone --filter=blob:none --sparse https://github.com/tukzedo/tukzedo-linux
		cd tukzedo-linux  &&  git sparse-checkout init --no-cone  &&  git sparse-checkout set utility
		sudo cp utility/*  /usr/local/sbin/
		~~~

		Alternately you can copy the helper scripts somewhere less permanent, and add that folder to your path.

	- Generate a new short unique number for the new clone, that we'll refer to as 'mUID'.

		- This will be is used as part of multiple device names - Luks volume, LVM, ZFS pools. But _not_ as any part of the hostname. That will be different. A common scenario where you want consistent device naming but a different hostname, is the drive physically moving - not being cloned - to different hardware. You want to be able to do that without the hassle of changing the 'mUID' everywhere. (Which wouldn't actually matter if the hostname was the same as the mUID and then you later changed only the hostname. But it's just nice to be explicit about the distinction. Also, most people and orgs have a preexisting convention for hostnames, which could be quite long. Device names, not so much.)

		- Use any tool you want or just make one up, but here are some options for "short" and "probably unique enough":

			~~~bash
			## Time-deterministic: POSIX time [UTC seconds since 1970] to minute precision, converted to RFC 4648 base32
			printf "%x" $(( $(date +"%s") / 60 )) | xxd -r -p | base32 | tr 'A-Z' 'a-z' | tr -d '='

			## Random and less ambiguous to human readers
			head -c 100 /dev/urandom | base64 | tr -cd '0123456789cdefhkmnrtvwx' | awk 'BEGIN{FS=""}{for(i=1;i<=NF;i++)if(!seen[$i]++)printf $i;print""}' | head -c 5; echo
			~~~

### Clone offline from a VM host

On a VM host with ZFS, the whole clone can be done from the host itself. The clone's image goes on a loop device, every rename happens in one pass, and there's one boot test at the end. It doesn't need a rescue VM, and the source is never written to. The steps below assume a libvirt host, and run as root on the host.

#### Older and newer layouts

- [creation.md](creation.md) describes the newer layout. It has a 4 GiB ESP and shim at `EFI/BOOT/BOOTX64.EFI`, and the USB unlock settings are in `/etc/tukzedo/usb-unlock.conf`. There isn't a bpool.

- Older installs differ. They have a 1 GiB ESP and a bpool, which may already be destroyed. Their USB unlock settings are constants inside `usb-unlock.sh`, and their key file is `.keys/<mUID>.hex`. `EFI/BOOT/BOOTX64.EFI` is systemd-boot itself, and there isn't a shim beside it.

- Check which one the source is before starting. The steps say where the two differ.

#### Variables

- Put these in a file and source it in each new shell. `old_mUID` is the source's mUID, and `mUID` is the new one:

	~~~bash
	cat > /root/clone-vars.sh <<'EOF'
	old_mUID=abcde
	mUID=k7q2x
	newHostname=myclone
	D=/path/to/vm/images
	R=/mnt/clone
	EOF
	source /root/clone-vars.sh
	~~~

- The source's LUKS passphrase goes in a file on a tmpfs, such as `/run/old.key`, mode 0600, without a trailing newline. It's used only as `--key-file`, and gets shredded at the end.

#### Copy the image

- Give the clone its own dataset, then copy the source into it. A `.vhdx` source needs `qemu-img convert`. A raw source can be a reflink copy. Hash the source in a second shell while the copy runs, and compare it with a hash taken earlier.

	~~~bash
	zfs create <pool>/<path>/${newHostname}
	qemu-img convert -p -f vhdx -O raw $D/source.vhdx $D/${newHostname}/${newHostname}.img
	zfs snapshot <pool>/<path>/${newHostname}@converted
	L=$(losetup -f -P --show $D/${newHostname}/${newHostname}.img)
	~~~

- Before every write to `$L`, check that it's still the clone:

	~~~bash
	[[ "$(losetup -nO BACK-FILE $L | xargs)" == "$D/${newHostname}/${newHostname}.img" ]] && echo OK
	~~~

- Traps on the host:
	- `zfs-auto-snapshot` from cron snapshots every pool the host imports, guest pools included. Turn `com.sun:auto-snapshot` off on the guest's datasets while they're imported, and put the old values back before export.
	- Host LVM has `event_activation` on, so opening the guest's LUKS activates the guest's VG right away. It also writes `/etc/lvm/backup` and `/etc/lvm/archive` files about the guest VG on the host. Remove them when done.

#### GPT and ESP

- `sgdisk -G` gives the disk and every partition a new GUID. Then rename the partitions and give the ESP a new serial:

	~~~bash
	sgdisk -G -c 1:UEFI_${mUID} -c 2:LUKS_${mUID} $L
	partx -u $L
	fatlabel -i ${L}p1 $(head -c4 /dev/urandom | od -An -tx1 | tr -d ' \n')
	fsck.fat -n ${L}p1; sgdisk -v $L
	~~~

- `fatlabel` may warn about differences between the boot sector and its backup, at offset 65. That's the dirty flag. If `fsck.fat -n` doesn't find any problems, it's harmless.

#### LUKS keyslots and a new volume key

- Every keyslot wraps the same volume key. Removing the old slots and adding new ones changes how the volume is opened, but the data is still encrypted with the old volume key. Anyone with an old header backup or an old key can still read it. Only `cryptsetup reencrypt` makes a new volume key.

- Find which slot each known key opens, then remove all but one:

	~~~bash
	for s in 0 1 2 3; do cryptsetup open --test-passphrase --key-file /run/old.key --key-slot $s ${L}p2 2>/dev/null && echo "slot $s"; done
	cryptsetup luksKillSlot --key-file /run/old.key ${L}p2 <slot>   ## once per slot to remove
	~~~

- Snapshot, then reencrypt offline. It rewrites the whole partition, so the pool needs free space for a full copy while the snapshots still reference the old blocks. A 230 GiB partition took about 27 minutes.

	~~~bash
	zfs snapshot <pool>/<path>/${newHostname}@pre-reencrypt
	cryptsetup reencrypt --key-file /run/old.key --key-slot <kept slot> --progress-frequency 15 ${L}p2
	cryptsetup luksDump ${L}p2 | grep -A3 '^Keyslots'
	~~~

- Reencrypting moves the kept key to a new slot number. Check again before anything else names a slot.

- Give the container a new UUID and its label. Older installs don't have a label.

	~~~bash
	cryptsetup luksUUID -q --uuid $(uuidgen) ${L}p2
	cryptsetup config --label LUKS_${mUID} ${L}p2
	~~~

- The keyslot plan for the clone, all `--pbkdf argon2id`:
	- The USB key file. If it's a whole file under 8 MiB, such as a photo or a song, cryptsetup reads all of it, and `--keyfile-size` isn't needed anywhere.
	- The stage 2 key file, `/etc/cryptkeys/${mUID}.key`, made with `head -c 48 /dev/urandom | base64 -w0`. Delete the old `/etc/cryptkeys/${old_mUID}.key`, and check that it doesn't open any slot.
	- A new passphrase. Leave the old passphrase's slot in place only until the new one is proven, then remove it.
	- The systemd-boot layout doesn't need a pbkdf2 slot. That slot was for GRUB.

- Test each slot with `cryptsetup open --test-passphrase --key-slot <n>`.

#### LVM

- `vgimportclone` gives the PV and the VG new UUIDs and the new name in one step. The LV UUIDs don't change, which is fine, since the device-mapper UUID includes the VG UUID.

	~~~bash
	cryptsetup open --key-file /run/old.key ${L}p2 crypt_${mUID}
	vgchange -an vg_${old_mUID}   ## host LVM activated it on open
	vgimportclone --basevgname vg_${mUID} /dev/mapper/crypt_${mUID}
	for lv in rpool bpool swap; do lvrename vg_${mUID} lv_${lv}_${old_mUID} lv_${lv}_${mUID}; done   ## no bpool on the newer layout
	vgchange -ay vg_${mUID}
	swaplabel -U $(uuidgen) -L swap_${mUID} /dev/vg_${mUID}/lv_swap_${mUID}
	~~~

- `vgimportclone` ignores `--config 'backup { backup=0 archive=0 }'`, so it writes backup files on the host anyway.

- Later, inside the chroot, run `vgcfgbackup vg_${mUID}` and move the old `/etc/lvm/backup/vg_${old_mUID}` aside.

#### ZFS

- Rename the pool as it's imported, then give it a new GUID. `-f` is needed, since the pool was last imported under the source's hostid.

	~~~bash
	zpool import -f -N -o cachefile=none -R $R -d /dev/mapper/vg_${mUID}-lv_rpool_${mUID} rpool_${old_mUID} rpool_${mUID}
	zfs get -s local com.sun:auto-snapshot -r rpool_${mUID}   ## note these, then set them to false while imported
	zpool reguid rpool_${mUID}
	zfs mount rpool_${mUID}/deb/ROOT   ## then the other datasets
	mount ${L}p1 $R/boot/efi
	~~~

- A destroyed bpool still has the old name and GUID on disk. Give it new ones, then destroy it again:

	~~~bash
	zpool import -D -d /dev/mapper/vg_${mUID}-lv_bpool_${mUID}   ## shows its numeric id
	zpool import -D -f -N -o cachefile=none -R $R -d /dev/mapper/vg_${mUID}-lv_bpool_${mUID} <id> bpool_${mUID}
	zpool reguid bpool_${mUID}; zpool destroy bpool_${mUID}
	~~~

- `reguid` doesn't change the vdev GUIDs, so `blkid` shows the same `UUID_SUB` on both disks. Pools are matched by pool GUID, so this doesn't matter.

- The first `zpool export` after unmounting can say the pool is busy. A second try a moment later works.

- The clone keeps every snapshot the source had. Those still hold the source's SSH host keys, key files and home data. Once the clone boots, take a fresh snapshot and destroy every one made before the copy.

#### Files in the mounted tree

- The hostname is in `/etc/hostname`, `/etc/hosts`, and `/etc/mailname`. Grep `/etc` for the old name too. On one install it was in exim4's `update-exim4.conf.conf` and in `/etc/dwww/dwww.conf`, and dwww also has it in debconf and in the ucf cache.

- Make a new machine-id and hostid:

	~~~bash
	systemd-id128 new > $R/etc/machine-id
	zgenhostid -f -o $R/etc/hostid $(head -c4 /dev/urandom | od -An -tx1 | tr -d ' \n')
	~~~

- In `/etc/fstab`, change the ESP UUID, the swap UUID, and any commented PARTUUID lines. `/etc/crypttab` names the mapper, the LUKS UUID, and the key file.

- `/etc/kernel/uki-cmdline.conf` needs `rd.luks.name=<uuid>=crypt_${mUID}`, every `rd.lvm.lv=` with the new names, and `root=ZFS=rpool_${mUID}/deb/ROOT`.

- A cloned ESP has the same systemd-boot seed as the source. Write 32 new random bytes to `loader/random-seed`.

- Replace root's `authorized_keys` if the clone should accept different keys.

- If Samba is enabled, check it too. Without a `netbios name` set, the name follows the hostname, and `secrets.tdb` and `passdb.tdb` still have the source's machine SID and users. Users may need adding again with `smbpasswd -a`.

#### Dracut modules

- `99usb-unlock` needs the stick's filesystem UUID, the LUKS UUID, the mapper name, and the key file path. They're in `/etc/tukzedo/usb-unlock.conf`, or in `usb-unlock.sh` itself on older installs. `usb-unlock.service` names the mapper too, in `Before=systemd-cryptsetup@crypt_<mUID>.service`.

- A vfat stick needs its drivers in the initrd. creation.md assumes ext4. Add an `installkernel()` to the module's `module-setup.sh`:

	~~~bash
	installkernel() {
		hostonly='' instmods usb_storage uas vfat nls_cp437 nls_iso8859_1 nls_utf8
	}
	~~~

- On older installs, `99zfs-force-import` names the bpool.

- `46sshd` puts the initrd's SSH host keys in every UKI. See the next step.

#### SSH host keys

- Make new system host keys, and new initrd host keys that differ from them:

	~~~bash
	rm -f $R/etc/ssh/ssh_host_* $R/etc/ssh/dracut_ssh_host_*
	for t in ed25519 ecdsa rsa; do ssh-keygen -q -t $t -N '' -C root@${newHostname} -f $R/etc/ssh/ssh_host_${t}_key; done
	for t in ed25519 ecdsa rsa; do ssh-keygen -q -t $t -N '' -C initrd-${newHostname} -f $R/etc/ssh/dracut_ssh_host_${t}_key; done
	ls $R/etc/ssh/dracut_ssh_host_*_key   ## Want 3 private keys
	~~~

- Trap: when only `dracut_ssh_host_*_key.pub` files exist, without their private halves, `46sshd` falls back to the system's own `/etc/ssh/ssh_host_*_key`. The system's real host private keys then end up in every UKI on the unencrypted ESP. On the source, they're also in every `/boot/initrd.img-*`, in ESP backups, and in UKI backup archives. Delete those copies from the clone.

#### Chroot

- Bind only what's needed, and give the chroot its own `/run`:

	~~~bash
	for m in dev dev/pts proc sys; do mount --bind /$m $R/$m; done
	mount -t tmpfs -o mode=755,size=512M tmpfs $R/run
	chroot $R /bin/bash
	~~~

	`--bind` rather than `--rbind` leaves the host's efivarfs out. The private `/run` hides the host's key file.

- Never run `mokutil`, `efibootmgr`, or `bootctl` without `--no-variables` in a chroot with efivarfs bound in. They'd write the host's NVRAM.

- `zpool` in the chroot talks to the host's kernel, so `zpool list` shows the host's pools too. `tkz_rebuild-uki` runs `zpool set cachefile=none` on every pool it sees. Put a `zpool` wrapper first on the chroot's PATH that hides every pool not ending in `_${mUID}`, and refuses any other pool name.

#### Secure Boot rekey

- Delete the source's MOK, `/etc/mok/mok.*`. Older installs also have a DKMS key of its own, `/var/lib/dkms/mok.key` and `mok.pub`. Delete it too, and point DKMS at the MOK with `/etc/dkms/framework.conf.d/tkz-mok.conf`, so one key signs EFI binaries and modules.

- Make the new MOK as in creation.md, `CN=${mUID} MOK Signing Key`.

- Re-sign every DKMS module for every kernel, including kernels without a UKI. Otherwise `zfs.ko` won't load under Secure Boot and the initrd can't import root. Rebuilding through DKMS works, but compiles zfs once per kernel.

- Then run `tkz_rebuild-uki` for each kernel that has a UKI, and `dracut --force` for every `/boot/initrd.img-*`. Those have the old hostid, the old unlock settings, and maybe the old SSH host keys.

- `sbsign` appends a signature rather than replacing one. Each `tkz_rebuild-uki` run re-signs every UKI on the ESP, so 3 runs leave UKIs with 3, 2, and 1 signatures, some still by the old key. Strip them all with `sbattach --remove` in a loop, sign once, and check:

	~~~bash
	for f in /boot/efi/EFI/Linux/*.efi /boot/efi/EFI/*/grubx64.efi /boot/efi/EFI/systemd/systemd-bootx64.efi; do sbverify --list "$f" | grep -c '^signature'; done   ## Want 1 each
	~~~

- On an older layout, `EFI/BOOT/BOOTX64.EFI` is systemd-boot signed by the MOK, without shim. A fresh VM's firmware doesn't have any boot entries, so it runs that file, and Secure Boot refuses it. Lay out `EFI/BOOT/` as creation.md does: shim as `BOOTX64.EFI`, with `mmx64.efi` and the signed systemd-boot as `grubx64.efi`. Leave `fbx64.efi` out of `EFI/BOOT/`. With it there, shim runs fallback, which writes a boot entry and resets.

- For a VM, put the new cert into the VM's NVRAM offline. It doesn't need MokManager or a one-time password. `605dab50-e046-4300-abb6-3dd810dd8b23` is shim's GUID.

	~~~bash
	virt-fw-vars -i /usr/share/OVMF/OVMF_VARS_4M.ms.fd -o ${newHostname}_VARS.fd --add-mok 605dab50-e046-4300-abb6-3dd810dd8b23 mok.crt
	install -o libvirt-qemu -g libvirt-qemu -m 600 ${newHostname}_VARS.fd /var/lib/libvirt/qemu/nvram/
	~~~

	`virt-fw-vars` is in Debian's `python3-virt-firmware`. The `.ms.fd` template already has the Microsoft keys with Secure Boot on. Real hardware still needs `mokutil --import` and MokManager.

#### Leftover identifier grep

- Grep the whole tree for old identifiers, binaries included, but leave out `home`, `proc`, `sys`, `dev`, and `run`. Do the ESP too. It took about 3.5 minutes.

	~~~bash
	find $R \( -path $R/proc -o -path $R/sys -o -path $R/dev -o -path $R/run -o -path $R/home \) -prune -o -type f -print0 \
		| xargs -0 -r grep -a -o -i -F -H -f /root/old-ids.txt | sort | uniq -c
	~~~

- `/root/old-ids.txt` has one pattern per line: the old mUID, the old hostname, the LUKS UUID, the ESP serial with and without its dash, the hostid, the machine-id in plain and dashed form, and the old pool GUIDs.

- What turned up and needed fixing: a dead GRUB `grub.cfg` on the ESP, dwww's debconf and ucf entries, an ESP backup tarball, and a UKI backup archive.

- What can stay as history: `/var/log`, including the old journal folder, the mail spool, generated doc caches, DKMS build logs, and shell history.

#### Teardown before the first boot

- Unmount, export, and close everything, then snapshot:

	~~~bash
	umount $R/run $R/sys $R/proc $R/dev/pts $R/dev $R/boot/efi
	zfs list -t snapshot -H -o name,creation -r rpool_${mUID} | tail   ## none from the host's cron
	zpool export rpool_${mUID}; vgchange -an vg_${mUID}; cryptsetup close crypt_${mUID}; losetup -d $L
	zfs snapshot <pool>/<path>/${newHostname}@pre-boot
	~~~

- Put the `com.sun:auto-snapshot` values back before the export.

#### The VM

- Copy the source's domain settings. That means q35, `OVMF_CODE_4M.ms.fd` with `secure-boot` and `enrolled-keys`, and SMM on. Put the NIC at the same PCI address, so the guest still sees `enp1s0`.

- A guest without `/etc/adjtime` reads the RTC as UTC, so set `<clock offset='utc'>`.

- Pass a USB key stick through by bus and device number when 2 sticks share a vendor and product ID. The device number changes on every replug, so update the domain's `<address bus= device=>` after one.

- Watch for a guest that runs its own libvirt. It has its own `default` network, usually `192.168.122.0/24`, the same as the host's NAT network. With that address local in the guest, the guest drops ARP from the host's `.1`, so it has a lease but doesn't get any traffic. Redefine the guest's network on another subnet, such as `192.168.123.0/24`, with a new UUID and MAC. Check for containers on the same subnet too.

- `virsh domifaddr` shows the initrd's lease, on the vNIC's MAC. After switch-root, networkd's `br0` asks for its own lease with a MAC from the machine-id. Use `virsh net-dhcp-leases default`, or `virsh domifaddr --source agent`.

#### First boot checks

- It unlocks from the stick without typing anything, and the greeter shows the new hostname.

- Inside: `hostname`, `hostid`, `zpool status`, `lsblk -o NAME,UUID,PARTUUID,PARTLABEL,LABEL`, `mokutil --sb-state`, and `modinfo -F signer zfs`. Each keyslot opens with `cryptsetup open --test-passphrase --key-slot <n>`.

- Detach the stick and boot once more. The passphrase prompt should come up.

- The clone also gets whatever the source missed from a later `creation.md`. An install older than 2026-10 may lack the ZFS mount generator, `tkz-zfs-mount-audit.service`, and `nfs` in `omit_dracutmodules`. Run `tkz_zfs-mount --audit-all --dry-run` to see what's hidden under its mountpoints.

- Check that `zfs-auto-snapshot` still makes snapshots: `journalctl -t zfs-auto-snap`. One install had a hand-edited date format with `[` in it, which ZFS rejects, so cron had made none for 8 months.

#### Test both disks in one system

- Boot one system with both disks attached, then the other, and check that neither confuses the two. This is the test the identifier changes are for.

- Use a temporary domain and leave the clone's own domain and NVRAM alone:
	- Both disks. Serve the source through `qemu-nbd -f vhdx --snapshot` on a unix socket. `--snapshot` puts every write in a temporary overlay that's discarded when qemu-nbd exits.
	- A copy of the clone's NVRAM, with the source's MOK cert added by `virt-fw-vars --add-mok`. If the source signs modules with a DKMS key of its own, add that cert too.
	- A new MAC, and a temporary isolated libvirt network.

- The source's MOK cert can be read from any EFI binary it signed, without opening its LUKS. `sbverify --list` names the signer, and the PKCS7 blob in the PE security directory has the cert in it. A DKMS cert isn't in any EFI binary, so it comes from `/var/lib/dkms/mok.pub` in the source's root, opened read-only.

- Trap: at each boot, OVMF drops the boot entries that don't match the domain's `<boot order='1'/>` disk. An older-layout source doesn't have shim at its fallback path, so it needs its own boot entry for `\EFI\debian\shimx64.efi` in the NVRAM copy, written right before the run that boots it. Without one, firmware refuses the source's fallback systemd-boot and boots the other disk instead, which then shows its own passphrase prompt. `virsh domblkstat` shows which disk was read.

- In each run, check:
	- `blkid` and `lsblk -o NAME,UUID,PARTUUID,PARTLABEL,LABEL` show 2 sets of IDs, and the only shared value is `UUID_SUB`.
	- `pvs` and `vgs` don't show any duplicate PV warnings.
	- `findmnt /boot/efi` is the booted disk's own ESP.
	- After opening the other disk's LUKS, `zpool import` lists only its pool, under its own name.

- Then open the other disk read-only, and read its hostname:

	~~~bash
	cryptsetup open --readonly --key-file /run/other.key /dev/disk/by-uuid/<other luks uuid> crypt_<other mUID>
	vgchange -ay vg_<other mUID>
	zpool import -f -o readonly=on -N -R /mnt/other -o cachefile=none rpool_<other mUID>
	zfs mount rpool_<other mUID>/deb/ROOT; cat /mnt/other/etc/hostname
	~~~

	`-f` is needed, since the hostids differ. A read-only import doesn't write anything, so it's safe here.

- Tear it down: `zfs unmount`, `zpool export`, `vgchange -an`, `cryptsetup close`, and `shred -u` the key file.

- Afterwards, hash the source image and compare.

#### Run the clone on Hyper-V

- Convert the image while the VM is off:

	~~~bash
	qemu-img convert -p -f raw -O vhdx -o subformat=dynamic ${newHostname}.img ${newHostname}.vhdx
	~~~

- Make a Generation 2 VM. Set its Secure Boot template to "Microsoft UEFI Certificate Authority", so firmware trusts shim. Then enroll the MOK in that VM's firmware, as in creation.md's "Turn on Secure Boot".

- Hyper-V doesn't have USB passthrough, so it boots on the passphrase fallback. The initrd is generic, so the `hv_*` drivers and `hyperv-keyboard` are in the UKI, and the passphrase can be typed at the VM's console.

- The NIC won't be `enp1s0` there. Check that the networkd file that bridges `enp1s0` into `br0` also matches the new name.

### Remaining steps to expand on and format better

- Copy virtual .img file to clone.img, or for a real drive, something like `sudo cat /dev/xyz > /destdir/clone.img`.
	- (With a more meaningful destination folder and filename.)

- Load clone.img into libvirt and/or Virtual Machine Manager GUI, along with a bootable rescue image, drive, or live iso.

- Change GPT identifiers and references
	- Boot into UEFI setup, disable secureboot
	- Reboot back into your rescue image, drive, or live iso.
	- Change the target's GPT UUID, GPT partition UUIDs, and filesystem PARTUUIDs and PARTLABELS.
		- Update all references, e.g. in /etc/fstab and dracut modules.
		- Notes:
			- This can and will be done non-destructively.
			- This works just as well on a virtual disk image as a real block device, and will survive the copy from .img to physical.
	- Reboot into the new system (in a VM) to make sure the system works with the new GPT UUIDS.

- Change LUKS2 identifiers, names, and references
	- Reboot back into your rescue image, drive, or live iso.
	- Change the Luks UUID and all references.
	- Change the Luks name and all references.
	- Reboot into the new system (in a VM) to make sure the system works with the new UUIDS and names.

- Change LUKS2 keys
	- Reboot back into your rescue image, drive, or live iso.
	- Add a new primary dracut/initrd password, note the keyslot and metadata. Make it reasonably complex if USB will be primary unlock. Store metadata and the password in a password manager.
		luksAddKey  --pbkdf argon2id
	- Remove all the other keyslots
	- Add a new LUKS password for Grub fallback, to something complex (due to weaker key encryption). Store metadata and the password in a password manager.
		sudo cryptsetup luksAddKey --pbkdf pbkdf2 --hash sha256
		- The systemd-boot layout doesn't use GRUB, so it doesn't need this slot.
	- Delete and create a new stage 2 key file ('/etc/cryptkeys/${mUID}') for Grub fallback. Store metadata, path, and contents in a password manager.
	- Create a new USB key file (on a new USB thumbdrive) for primary unlock. Store metadata, path, and contents in a password manager.
	- Reboot into the new system (VM) to make sure the new keys work. Test all the new keyslots and unlock methods.
	- Removing keyslots doesn't change the volume key. That takes `cryptsetup reencrypt`, before the new keys are added. See [LUKS keyslots and a new volume key](#luks-keyslots-and-a-new-volume-key).

- Change LVM names and references
	- Reboot back into your rescue image, drive, or live iso.
	- Make the changes
		- See [LVM](#lvm).
	- Reboot into the new system (VM) to make sure the system works with the new names.

- Change ZFS hostid and pool names
	- Reboot back into your rescue image, drive, or live iso.
	- Make the changes
		- See [ZFS](#zfs). The hostid is `/etc/hostid` in the clone's root, set with `zgenhostid`.
	- Reboot into the new system (VM) to make sure the system works with the new names.

- Change systemd hostid, system hostname, and optionally static IP.
	- These are done within the running target system, so probably no reboot necessary from the previous step.
	- The systemd ID is `/etc/machine-id`. The system's SSH host keys and the initrd's change too. See [SSH host keys](#ssh-host-keys).
	- Make the changes
	- Reboot to make sure everything works.

- Change SecureBoot signing key
	- Create new mok keys
	- Re-sign everything
		- That includes every DKMS module for every kernel. See [Secure Boot rekey](#secure-boot-rekey).
	- Build new UKI EFI[s] (and to be safe for testing, Grub)

- Test both disks in one system. See [Test both disks in one system](#test-both-disks-in-one-system).

- Optionally clone image to new real hardware drive
	- Map the physical device into the same VM as the .img file to clone.
	- Boot back into your rescue image, drive, or live iso.
	- Clone the entire updated .img file directly to the target `/dev/...` block device, using `cat`, `dd`, `pv`, or `ddrescue` etc.
		- Either as a source block device as already presented by the VM, or directly from the .img file.
		- Deal with the entire block devices, not individual partitions.
	- Non-destructively expand partition 2 (Luks) to fill empty space.
	- Non-destructively expand LVM2 (holding rpool) to fill empty space.
	- Import rpool and insure it auto-expands
	- Reboot into the new system (VM) to make sure the system works.

- Optionally run the clone on Hyper-V. See [Run the clone on Hyper-V](#run-the-clone-on-hyper-v).

- Optionally Enable SecureBoot on final target system
	- Boot into UEFI, disable secureboot
	- Boot into new system on new target hardware
	- Create new mok keys
	- Enroll new keys on new system
		- For a VM, the cert can go into its NVRAM file offline instead. See [Secure Boot rekey](#secure-boot-rekey).
	- Reboot, accept new keys
	- Reboot again into UEFI, enable secureboot
	- Reboot final time, test.

## Document history

- 2026-04-02: Template added to Git project.

- 2026-04-13: Progress on converting crude list into workable document.

- 2026-11-26: Added cloning offline from a VM host, the both-disks test, Hyper-V, and corrections from a real clone.

## Copyright and license

> Copyright © 2026 t00mietum (CryptogID: ปʬϝღถɔ4რఠΔթะ9ƾǝu)<br>
> Licensed under GNU GPL v2 <https://www.gnu.org/licenses/gpl-2.0.html>. No warranty.
