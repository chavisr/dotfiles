# Void Linux: encrypted Btrfs root and swap

Fresh installation using the Void x86_64 **glibc** live image, UEFI, GRUB,
runit, mkinitcpio, and Btrfs. No LVM. Swap uses a new random key at each boot: normal
sleep works, but **hibernation is not supported**.

**These steps erase the selected disk's existing installation. Back up first.
Do not run them on your running Artix system.** Check device names before
formatting. This is a manual installation; do not run `void-installer`.

| Partition | Size | Purpose |
| --- | --- | --- |
| `/dev/vda1` | 1 GiB | EFI System Partition, FAT32, mounted at `/boot` |
| `/dev/vda2` | 4 GiB | Random-key encrypted swap |
| `/dev/vda3` | Remaining space | LUKS2 container with Btrfs root and subvolumes |

`/dev/vda` is an example disk. Replace it and every partition path throughout
this guide with your target disk; an NVMe disk might use `/dev/nvme0n1` and
`/dev/nvme0n1p1`, `/dev/nvme0n1p2`, `/dev/nvme0n1p3`.

Root and swap are encrypted. `/boot` is not encrypted, so GRUB can load the
kernel and initramfs without unlocking LUKS. Do not put a root-unlock keyfile
on `/boot` or embed one in this initramfs.

Use these sibling subvolumes inside the single encrypted Btrfs filesystem:

| Subvolume | Mount point | Contents |
| --- | --- | --- |
| `@` | `/` | System, including `/var/db/xbps` and `/var/lib` |
| `@home` | `/home` | User files |
| `@log` | `/var/log` | Logs retained across root rollback |
| `@cache` | `/var/cache` | Regenerable caches |
| `@snapshots` | `/.snapshots` | Manual root snapshots and matching boot archives |

They share free space. Root snapshots exclude the other subvolumes and the
separate `/boot`; keeping the XBPS database in `@` lets it roll back with
installed packages. This guide uses `compress=zstd:3` and the normal `relatime`
default. See the [Btrfs subvolume documentation](https://btrfs.readthedocs.io/en/latest/Subvolumes.html)
and [mount options](https://man.voidlinux.org/btrfs.5).

## 1. Live environment: prepare

Boot the Void live image in UEFI mode. Log in as `root` (live-image password:
`voidlinux`). All installation commands below run as root, without sudo.
Stop after any failed command and resolve the error before continuing.

```sh
test -d /sys/firmware/efi && echo 'UEFI boot confirmed'
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
ip link
```

If the UEFI check prints nothing, reboot the live image in UEFI mode.
Secure Boot must be disabled for this guide's unsigned boot setup.

Connect Ethernet for the installation, or configure Wi-Fi on the live image.
For WPA2 Wi-Fi, replace `YOUR_SSID` below; `wpa_passphrase` reads the password
from standard input when you enter it and press Enter:

```sh
wpa_passphrase 'YOUR_SSID' >> /etc/wpa_supplicant/wpa_supplicant.conf
ln -s /etc/sv/wpa_supplicant /var/service/
sv restart wpa_supplicant
```

If the service link already exists, skip that `ln` command. Ensure the live
image's `dhcpcd` service is running (`sv status dhcpcd`; enable its service
link if absent). For WPA3 or enterprise Wi-Fi, use the linked wireless docs.

```sh
ping -c 3 repo-default.voidlinux.org
date -u
xbps-install -Syu
```

If XBPS updates itself first, run `xbps-install -Syu` again to finish.

```sh
xbps-install -S xtools cryptsetup dosfstools btrfs-progs chrony
chronyd -q
```

Ensure the clock is correct before continuing. If an NTP daemon is already
running, use it instead of starting a second daemon.

## 2. Live environment: partition and format

```sh
cfdisk /dev/vda
```

Use a GPT partition table and the sizes above. Set partition 1 to **EFI
System**, partition 2 to **Linux swap**, and partition 3 to **Linux filesystem**.
Write the table only after confirming the correct disk is selected. Check that
the target partitions are not mounted and have no active swap or mappings.

```sh
lsblk -f /dev/vda
swapon --show

cryptsetup luksFormat --type luks2 /dev/vda3
cryptsetup open /dev/vda3 cryptroot
mkfs.btrfs -L void-root /dev/mapper/cryptroot
mount -o subvolid=5 /dev/mapper/cryptroot /mnt

btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@home
btrfs subvolume create /mnt/@log
btrfs subvolume create /mnt/@cache
btrfs subvolume create /mnt/@snapshots
umount /mnt

mount -o compress=zstd:3,subvol=@ /dev/mapper/cryptroot /mnt
mkdir -p /mnt/home /mnt/var/log /mnt/var/cache /mnt/.snapshots /mnt/boot
mount -o compress=zstd:3,subvol=@home /dev/mapper/cryptroot /mnt/home
mount -o compress=zstd:3,subvol=@log /dev/mapper/cryptroot /mnt/var/log
mount -o compress=zstd:3,subvol=@cache /dev/mapper/cryptroot /mnt/var/cache
mount -o compress=zstd:3,subvol=@snapshots /dev/mapper/cryptroot /mnt/.snapshots
chmod 700 /mnt/.snapshots

mkfs.fat -F 32 /dev/vda1
mount -o umask=0077 /dev/vda1 /mnt/boot
```

Keep the Btrfs default subvolume at its original top level (ID 5). The mounts,
`fstab`, and kernel command line will explicitly select `@` for root.

Leave partition 2 unused for now. The installed system will create encrypted
swap at boot. Do not run `mkswap` or `swapon` on the raw partition.

## 3. Live environment: install Void

```sh
mkdir -p /mnt/var/db/xbps/keys
cp /var/db/xbps/keys/* /mnt/var/db/xbps/keys/

XBPS_ARCH=x86_64 xbps-install -S -r /mnt \
  -R https://repo-default.voidlinux.org/current \
  base-system cryptsetup btrfs-progs dosfstools grub-x86_64-efi efibootmgr \
  vim sudo iwd dbus openresolv chrony sof-firmware

xgenfstab -U /mnt > /mnt/etc/fstab
cat /mnt/etc/fstab
xchroot /mnt /bin/bash
```

The generated `fstab` should contain all five Btrfs mounts and `/boot`. Review
it inside the chroot as shown below. Remove any unrelated live-environment
swap entries if present. `base-system` supplies
the kernel and its dependencies; there are no `*-dinit` packages on Void.

## 4. Inside chroot: basic configuration

```sh
chown root:root /
chmod 755 /
ln -sf /usr/share/zoneinfo/Asia/Bangkok /etc/localtime
hwclock --systohc --utc
vim /etc/rc.conf
```

Leave `HARDWARECLOCK` at UTC. Comment out any active `TIMEZONE` setting so it
does not override the `/etc/localtime` link.

```sh
vim /etc/default/libc-locales
```

Uncomment `en_US.UTF-8 UTF-8`, then:

```sh
xbps-reconfigure -f glibc-locales
cat > /etc/locale.conf <<'EOF'
LANG=en_US.UTF-8
LC_COLLATE=C
EOF

echo x13 > /etc/hostname
cat >> /etc/hosts <<'EOF'
127.0.1.1 x13.localdomain x13
EOF

passwd
useradd -m -G wheel -s /bin/bash chavi
passwd chavi
EDITOR=vim visudo
```

Uncomment `%wheel ALL=(ALL:ALL) ALL` (or the existing equivalent wheel rule).

For the Intel CPU assumed by the original Artix guide, install microcode:

```sh
xbps-install -S void-repo-nonfree
xbps-install -S intel-ucode
```

For an AMD machine instead, skip these two commands and use
`xbps-install -S linux-firmware-amd`.

## 5. Inside chroot: encrypted swap and filesystem mounts

Use the swap partition's **PARTUUID**, which survives reformatting. Its
filesystem UUID will change at every boot and must not be used in `fstab`.

```sh
blkid -s PARTUUID -o value /dev/vda2
vim /etc/crypttab
```

Add this line, replacing `SWAP_PARTUUID_HERE` with the output above:

```text
cryptswap PARTUUID=SWAP_PARTUUID_HERE /dev/urandom swap,cipher=aes-xts-plain64,size=256
```

The partition identifier must point to **partition 2**: `swap` causes this
device's encrypted mapping to be formatted on each boot. Void's runit parser
uses `swap` to select plain dm-crypt; do **not** add the unsupported `plain`
option from some other distributions' examples. No LUKS header or persistent
swap key is needed.

```sh
blkid -s UUID -o value /dev/mapper/cryptroot
blkid -s UUID -o value /dev/vda1
vim /etc/fstab
```

Normalize the generated entries to this layout, replacing `ROOT_UUID_HERE`
with the Btrfs UUID and `EFI_UUID_HERE` with the FAT32 UUID. All five Btrfs
entries use the **same filesystem UUID** and different `subvol=` paths.
Use one entry per mount point and exactly one swap entry:

```text
UUID=ROOT_UUID_HERE /           btrfs defaults,compress=zstd:3,subvol=@          0 0
UUID=ROOT_UUID_HERE /home       btrfs defaults,compress=zstd:3,subvol=@home      0 0
UUID=ROOT_UUID_HERE /var/log    btrfs defaults,compress=zstd:3,subvol=@log       0 0
UUID=ROOT_UUID_HERE /var/cache  btrfs defaults,compress=zstd:3,subvol=@cache     0 0
UUID=ROOT_UUID_HERE /.snapshots btrfs defaults,compress=zstd:3,subvol=@snapshots 0 0
UUID=EFI_UUID_HERE  /boot       vfat  defaults,umask=0077                       0 2
/dev/mapper/cryptswap none swap defaults 0 0
```

Remove generated `subvolid=` options: recovery recreates `@` with a new numeric
ID, while its name stays the same. Btrfs entries use a final fsck pass number
of `0`; do not configure automatic `btrfs check --repair` at boot.

Void's early boot scripts process `/etc/crypttab` before enabling swap; no
separate runit cryptsetup service needs enabling. Root is unlocked by mkinitcpio's
`encrypt` hook using the kernel arguments configured next, so do not add a second root
unlock entry here.

## 6. Inside chroot: mkinitcpio and GRUB

Install mkinitcpio and its separate encryption hook package, then select it
as Void's initramfs generator for kernel installation and updates:

```sh
xbps-install -S mkinitcpio mkinitcpio-encrypt
xbps-alternatives -l -g initramfs
xbps-alternatives -s mkinitcpio
vim /etc/mkinitcpio.conf
```

Set the active `MODULES` and `HOOKS` lines to:

```sh
MODULES=(btrfs)
HOOKS=(base udev microcode modconf keyboard keymap consolefont block encrypt filesystems fsck)
```

If `MODULES` already contains drivers you deliberately need, keep them and
add `btrfs`. This explicitly includes the root filesystem driver. The
`filesystems` hook supplies filesystem support; this single-device layout
does not need a separate `btrfs` hook. The `fsck` hook can handle other
filesystems; it does not turn Btrfs into an ext4-style boot-time fsck setup.

Omitting `autodetect` produces a generic image without relying on the live
system's hardware detection. Keep `keyboard` and `keymap` before `encrypt`
so the passphrase prompt has keyboard support, and `encrypt` before
`filesystems` so root is unlocked before mounting. This uses the BusyBox/udev
hooks appropriate for Void's runit setup. Leave `FILES` empty; do not include
a root-unlock keyfile. The `microcode` hook includes the CPU microcode
installed earlier.

```sh
blkid -s UUID -o value /dev/vda3
blkid -s UUID -o value /dev/mapper/cryptroot
vim /etc/default/grub
```

Set the following line, replacing the placeholders with those two UUIDs in
the same order. Preserve any other kernel arguments you deliberately need.

```text
GRUB_CMDLINE_LINUX="cryptdevice=UUID=LUKS_UUID_HERE:cryptroot root=UUID=ROOT_UUID_HERE rootfstype=btrfs rootflags=subvol=@"
```

Use `GRUB_CMDLINE_LINUX` so these essential arguments also apply to recovery
entries. Remove conflicting root, encryption, or subvolume arguments from
`GRUB_CMDLINE_LINUX_DEFAULT`; it can retain display options such as `quiet`.

The `encrypt` hook uses `cryptdevice=` to open the LUKS container as
`/dev/mapper/cryptroot`; `root=UUID=` identifies the Btrfs filesystem inside it,
and `rootflags=subvol=@` selects its root subvolume.
Do not add `rd.luks.uuid=`, `rd.lvm.vg`, or resume/hibernation arguments.
Leave `GRUB_ENABLE_CRYPTODISK` unset: `/boot` is outside encryption.

```sh
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=Void
```

If EFI variables are unavailable despite booting in UEFI mode, check
`mountpoint /sys/firmware/efi/efivars`. If it is not mounted, run
`mount -t efivarfs efivarfs /sys/firmware/efi/efivars`, then retry.

## 7. Inside chroot: networking and services

Configure IWD to handle Wi-Fi addresses and use openresolv for DNS:

```sh
mkdir -p /etc/iwd
cat > /etc/iwd/main.conf <<'EOF'
[General]
EnableNetworkConfiguration=true
UseDefaultInterface=true

[Network]
RoutePriorityOffset=200
NameResolvingService=resolvconf
EOF

ln -s /etc/sv/dbus /etc/runit/runsvdir/default/
ln -s /etc/sv/iwd /etc/runit/runsvdir/default/
ln -s /etc/sv/chronyd /etc/runit/runsvdir/default/
ls -l /etc/runit/runsvdir/default/
```

If a correct service link already exists, leave it in place. Do not enable
`wpa_supplicant`, NetworkManager, or a second NTP daemon alongside this setup.
If a `dhcpcd` service link is already enabled, edit `/etc/dhcpcd.conf` and add
`denyinterfaces wlan* wlp*` so it does not compete with IWD for Wi-Fi addresses.
Adjust those patterns if your Wi-Fi interface has another name.

The chroot uses `/etc/runit/runsvdir/default/` rather than `/var/service/` to
enable services for the installed system. Wi-Fi credentials from the live
image are not copied; reconnect with `iwctl` after the first boot.

## 8. Inside chroot: finish and check

Reconfiguring all packages runs the selected mkinitcpio kernel hook and writes
Void's versioned `/boot/initramfs-<kernel-version>.img` files. For later
initramfs configuration changes, reconfigure each installed `linux<X>.<Y>`
kernel package with `xbps-reconfigure -f linux<X>.<Y>` (replace the placeholder
with its actual package name). This guide does not use Arch-style presets or
`mkinitcpio -P`.

```sh
xbps-reconfigure -fa
grub-mkconfig -o /boot/grub/grub.cfg

cat /etc/crypttab
cat /etc/fstab
grep '^GRUB_CMDLINE_LINUX' /etc/default/grub
ls -lh /boot/vmlinuz* /boot/initramfs* /boot/grub/grub.cfg
xbps-alternatives -l -g initramfs
grep -E '^(MODULES|HOOKS)=' /etc/mkinitcpio.conf
grep -E 'linux.*cryptdevice=UUID=' /boot/grub/grub.cfg
findmnt --verify --verbose
findmnt -R / -t btrfs,vfat
btrfs subvolume list /
```

Check that the generated GRUB Linux lines select `subvol=@` (or the equivalent
`subvol=/@`) and do not pin root to an old `subvolid`. GRUB can add a subvolume
argument automatically; if it duplicates your explicit argument, both must
select the same `@` subvolume. `findmnt --verify` may report the inactive
`cryptswap` mapping as missing inside the chroot; verify its PARTUUID manually.
Resolve other mount errors. Confirm all Btrfs mounts use `compress=zstd:3`.

Do not reboot if package configuration, initramfs generation, or GRUB
installation failed. Ensure all UUID placeholders have been replaced and
that the root and swap partitions have not been confused.

## 9. Back in live environment: reboot

```sh
exit
umount -R /mnt
cryptsetup close cryptroot
reboot
```

Remove the live USB when appropriate. Enter the root LUKS passphrase at the
initramfs prompt. Swap does not prompt for a password.

## 10. Installed system: verify

Log in as root for these checks:

```sh
lsblk -f
swapon --show
cryptsetup status cryptswap
findmnt /
findmnt /boot
btrfs subvolume show /
btrfs subvolume list /
btrfs filesystem usage /
cat /proc/cmdline
sv status dbus iwd chronyd
```

Expect a Btrfs crypt mapping beneath partition 3 with `@` mounted at `/`, the
four other subvolumes at their configured paths, and `cryptswap`
beneath partition 2 marked `[SWAP]`. `swapon` may show `/dev/dm-N`; use
`lsblk` to confirm that it is the encrypted mapping, not the raw partition.

Connect Wi-Fi interactively (replace the interface and SSID as needed):

```sh
iwctl
```

At the `iwctl` prompt:

```text
device list
station wlan0 scan
station wlan0 get-networks
station wlan0 connect YOUR_SSID
exit
```

Then verify connectivity, clock synchronization, and update:

```sh
ping -c 3 repo-default.voidlinux.org
chronyc tracking
xbps-install -Syu
```

Reboot once more and check that root unlock, encrypted swap, and saved Wi-Fi
connect automatically. Random-key swap protects future writes; creating it
does not securely erase every old plaintext sector on a previously used disk.

## 11. Installed system: Btrfs maintenance and snapshots

Run these commands as root. Check filesystem space and `/boot` space before
large updates or snapshots:

```sh
btrfs filesystem usage /
btrfs device stats /
df -h /boot
```

Leave working space for metadata and future writes; snapshots retain old
extents as files change. Review `vkpurge list` before removing obsolete
kernels, and keep a known-working kernel. The 1 GiB EFI partition can fill
with several generic initramfs images. See [Void kernel maintenance](https://docs.voidlinux.org/config/kernel.html#removing-old-kernels).

Run a scrub periodically, for example monthly, while the filesystem is mounted:

```sh
btrfs scrub start -B /
btrfs scrub status /
```

Scrub checks data and metadata checksums. Repair requires a good redundant
copy; ordinary single-device data usually has only one copy. Investigate
reported errors and maintain external backups. See [Btrfs scrub](https://btrfs.readthedocs.io/en/latest/btrfs-scrub.html).

LUKS discard passthrough is not enabled here. Do not expect `fstrim /` to work
through this mapping without separately enabling and evaluating discard
passthrough. No systemd timers or services are used by this guide.

### Take a root snapshot before an update

Finish all package operations and stop applications/services that need
application-consistent backups, especially databases in `/var/lib`. Keep
the system quiet through the snapshot and boot archive steps. Replace
`before-update-01` with a unique name each time:

```sh
mkdir -m 700 /.snapshots/before-update-01
btrfs subvolume snapshot -r / /.snapshots/before-update-01/root
tar -C /boot -cpf /.snapshots/before-update-01/boot.tar .
tar -tf /.snapshots/before-update-01/boot.tar > /dev/null
sync
```

Stop if any command fails; do not treat an incomplete pair as a recovery
point. The snapshot includes system files, the package database, and kernel
modules. The matching archive preserves `/boot` files from the same installed
state. `/home`, logs, caches, and existing snapshots require their own backup
policy. Snapshots share the original disk and are not external backups.
See [snapshot semantics](https://btrfs.readthedocs.io/en/latest/Subvolumes.html)
and [snapshot commands](https://btrfs.readthedocs.io/en/latest/btrfs-subvolume.html).

To remove a no-longer-needed recovery point, first confirm its name and that
you no longer need either part, then run these commands with that exact name:

```sh
btrfs subvolume delete /.snapshots/before-update-01/root
rm -- /.snapshots/before-update-01/boot.tar
rmdir /.snapshots/before-update-01
```

### Recover a root snapshot from the live image

This replaces the active root with a writable copy of the selected snapshot.
System data inside `@`, including `/var/lib`, returns to the snapshot's state.
The other subvolumes retain their current data. Use this for a broken update,
not as a filesystem-corruption repair procedure.

Boot the Void live image in UEFI mode, become root, and ensure `cryptsetup`,
`btrfs-progs`, and `xtools` are available. Stop after any failure. Verify the
target device paths again; do not repeat partitioning or formatting commands.
Assume the target is unmounted and its mapping is closed:

```sh
cryptsetup open /dev/vda3 cryptroot
mkdir -p /mnt/btrfs
mount -o subvolid=5 /dev/mapper/cryptroot /mnt/btrfs
btrfs subvolume list /mnt/btrfs
ls -lh /mnt/btrfs/@snapshots/before-update-01/boot.tar
tar -tf /mnt/btrfs/@snapshots/before-update-01/boot.tar > /dev/null
```

Confirm the selected snapshot and its matching archive exist. Choose an
unused name in place of `@failed-01`, and check that no target subvolume is
mounted elsewhere. Preserve the failed root, then recreate `@`:

```sh
test ! -e /mnt/btrfs/@failed-01
mv /mnt/btrfs/@ /mnt/btrfs/@failed-01
btrfs subvolume snapshot /mnt/btrfs/@snapshots/before-update-01/root /mnt/btrfs/@
umount /mnt/btrfs

mount -o compress=zstd:3,subvol=@ /dev/mapper/cryptroot /mnt
mkdir -p /mnt/home /mnt/var/log /mnt/var/cache /mnt/.snapshots /mnt/boot
mount -o compress=zstd:3,subvol=@home /dev/mapper/cryptroot /mnt/home
mount -o compress=zstd:3,subvol=@log /dev/mapper/cryptroot /mnt/var/log
mount -o compress=zstd:3,subvol=@cache /dev/mapper/cryptroot /mnt/var/cache
mount -o compress=zstd:3,subvol=@snapshots /dev/mapper/cryptroot /mnt/.snapshots
mount -o umask=0077 /dev/vda1 /mnt/boot
```

Archive the current boot files before restoring the matching archive. Use a
new archive filename each recovery; confirm it does not already exist:

```sh
test ! -e /mnt/.snapshots/boot-before-recovery-01.tar
tar -C /mnt/boot -cpf /mnt/.snapshots/boot-before-recovery-01.tar .
tar -C /mnt/boot --no-same-owner --no-same-permissions -xf /mnt/.snapshots/before-update-01/boot.tar
xchroot /mnt /bin/bash
```

Inside the chroot, check `/etc/fstab` and `/etc/default/grub` still select `@`
by name. List the restored modules and boot files:

```sh
ls /usr/lib/modules
ls /boot/vmlinuz* /boot/initramfs*
xbps-reconfigure -fa
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=Void
grub-mkconfig -o /boot/grub/grub.cfg
```

Restoring the archive overwrites matching filenames but retains newer files.
GRUB may therefore also list newer kernels whose modules are absent from the
restored root. At first boot, explicitly select a restored kernel whose
version has a matching directory in `/usr/lib/modules`; do not assume the
first menu entry is suitable. Preserve the newer files until recovery works.

Check generation succeeded and the intended GRUB entry has matching kernel,
initramfs, root UUID, and `subvol=@` arguments. Then:

```sh
exit
umount -R /mnt
cryptsetup close cryptroot
reboot
```

Repeat the installed-system checks in section 10. The preserved `@failed-01`
still occupies space; retain it until you have recovered any needed files.

## References

- [Void chroot installation](https://docs.voidlinux.org/installation/guides/chroot.html)
- [Void initramfs generator selection](https://docs.voidlinux.org/config/kernel.html#changing-the-default-initramfs-generator)
- [Void mkinitcpio packages, including encryption support](https://github.com/void-linux/void-packages/blob/master/srcpkgs/mkinitcpio/template)
- [mkinitcpio encrypt hook](https://github.com/archlinux/mkinitcpio/blob/master/hooks/encrypt)
- [Void encryption guide](https://docs.voidlinux.org/installation/guides/fde.html)
  uses a different layout with encrypted `/boot` and LVM; its keyfile and
  GRUB cryptodisk steps do not apply here.
- [Void crypttab implementation](https://github.com/void-linux/void-runit/blob/master/crypt.awk)
- [Void runit services](https://docs.voidlinux.org/config/services/index.html)
- [Void IWD configuration](https://docs.voidlinux.org/config/network/iwd.html)
- [Live-image wpa_supplicant configuration](https://docs.voidlinux.org/config/network/wpa_supplicant.html)
- [Void date and time](https://docs.voidlinux.org/config/date-time.html)
- [Void firmware and microcode](https://docs.voidlinux.org/config/firmware.html)
- [Btrfs subvolumes and snapshot boundaries](https://btrfs.readthedocs.io/en/latest/Subvolumes.html)
- [Btrfs mount options](https://man.voidlinux.org/btrfs.5)
- [Btrfs subvolume commands](https://btrfs.readthedocs.io/en/latest/btrfs-subvolume.html)
- [Btrfs scrub](https://btrfs.readthedocs.io/en/latest/btrfs-scrub.html)
- [mkinitcpio filesystem hook](https://github.com/archlinux/mkinitcpio/blob/master/install/filesystems)

Adapted from `void-encrypt.md`. Btrfs, mkinitcpio selection, and Void crypttab
references checked 2026-10-02.
This guide has not been boot-tested on a fresh Void installation.
