# Void Linux: encrypted root and swap (dracut)

Fresh installation using the Void x86_64 **glibc** live image, UEFI, GRUB,
runit, and ext4. No LVM. Swap uses a new random key at each boot: normal
sleep works, but **hibernation is not supported**.

dracut is Void's default initramfs generator, so unlike the mkinitcpio variant
of this guide nothing has to be switched with `xbps-alternatives`. The image
is built as a generic (non-host-only) initramfs: this deliberately avoids
relying on hardware or mount detection inside the live system's chroot, where
the root filesystem is already an open LUKS mapping.

**These steps erase the selected disk's existing installation. Back up first.
Do not run them on your running Artix system.** Check device names before
formatting. This is a manual installation; do not run `void-installer`.

| Partition | Size | Purpose |
| --- | --- | --- |
| `/dev/vda1` | 1 GiB | EFI System Partition, FAT32, mounted at `/boot` |
| `/dev/vda2` | 4 GiB | Random-key encrypted swap |
| `/dev/vda3` | Remaining space | LUKS2 container with ext4 root |

Root and swap are encrypted. `/boot` is not encrypted, so GRUB can load the
kernel and initramfs without unlocking LUKS. Do not put a root-unlock keyfile
on `/boot` or embed one in this initramfs.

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
xbps-install -S xtools cryptsetup dosfstools e2fsprogs chrony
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
mkfs.ext4 /dev/mapper/cryptroot
mount /dev/mapper/cryptroot /mnt

mkfs.fat -F 32 /dev/vda1
mkdir -p /mnt/boot
mount /dev/vda1 /mnt/boot
```

Leave partition 2 unused for now. The installed system will create encrypted
swap at boot. Do not run `mkswap` or `swapon` on the raw partition.

## 3. Live environment: install Void

```sh
mkdir -p /mnt/var/db/xbps/keys
cp /var/db/xbps/keys/* /mnt/var/db/xbps/keys/

XBPS_ARCH=x86_64 xbps-install -S -r /mnt \
  -R https://repo-default.voidlinux.org/current \
  base-system cryptsetup grub-x86_64-efi efibootmgr \
  vim sudo iwd dbus openresolv chrony sof-firmware

xgenfstab -U /mnt > /mnt/etc/fstab
cat /mnt/etc/fstab
xchroot /mnt /bin/bash
```

The generated `fstab` should contain the target root and `/boot`. Remove any
unrelated live-environment swap entries if present. `base-system` supplies
the kernel and its dependencies; there are no `*-dinit` packages on Void.
dracut is already present: it is a dependency of `linux-base`, which the
`linux` meta package pulls in.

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
`xbps-install -S linux-firmware-amd`. Both packages ship a dracut drop-in
(`early_microcode=yes`) and install their files under `/usr/lib/firmware`, so
dracut folds the microcode into the initramfs with no extra configuration.

## 5. Inside chroot: encrypted swap

Use the swap partition's **PARTUUID**, which survives reformatting. Its
filesystem UUID will change at every boot and must not be used in `fstab`.

```sh
blkid -s PARTUUID -o value /dev/vda2
vim /etc/crypttab
```

Add this line, replacing `SWAP_PARTUUID_HERE` with the output above:

```text
cryptswap PARTUUID=SWAP_PARTUUID_HERE /dev/urandom swap,cipher=aes-xts-plain64,size=512
```

The partition identifier must point to **partition 2**: `swap` causes this
device's encrypted mapping to be formatted on each boot. Void's runit parser
uses `swap` to select plain dm-crypt; do **not** add the unsupported `plain`
option from some other distributions' examples. No LUKS header or persistent
swap key is needed. `size=512` selects AES-256-XTS, matching the LUKS2 root;
the widely copied `size=256` is AES-128-XTS — `cryptsetup status cryptswap`
prints the difference as `keysize: 512` versus `keysize: 256`.

```sh
vim /etc/fstab
```

Add exactly one swap entry, removing any old swap entry:

```text
/dev/mapper/cryptswap none swap defaults 0 0
```

Void's early boot scripts process `/etc/crypttab` before enabling swap; no
separate runit cryptsetup service needs enabling. This swap entry is plain
dm-crypt, not LUKS, so dracut ignores it: dracut only copies `/etc/crypttab`
into host-only images and then keeps LUKS devices only. Root is unlocked by
dracut from the kernel command line configured next, so do not add a second
root unlock entry here.

## 6. Inside chroot: dracut and GRUB

dracut is installed and selected by default. Confirm it is the active
initramfs alternative:

```sh
xbps-alternatives -l -g initramfs
```

If another generator such as mkinitcpio is selected (for example because an
older guide was followed), switch back with `xbps-alternatives -s dracut`.

dracut builds host-only images by default. That is the wrong choice here:
inside this chroot the root device is already the open mapping
`/dev/mapper/cryptroot` with an ext4 filesystem, so host detection does not
see a `crypto_LUKS` device and can leave the crypt module out of the image.
Force a generic image with a drop-in:

```sh
mkdir -p /etc/dracut.conf.d
cat > /etc/dracut.conf.d/10-crypt.conf <<'EOF'
# Build a generic image instead of a host-only one.
hostonly="no"
# Do not pull every GPU driver and its firmware into the initramfs.
omit_dracutmodules+=" drm "
EOF
```

In generic mode dracut includes the `crypt` module automatically because
`cryptsetup` is installed. No `install_items`, keyfile, or `add_dracutmodules`
line is needed. Do not copy the keyfile-based `/etc/dracut.conf.d/10-crypt.conf`
from the Void full-disk-encryption guide.

The `omit_dracutmodules` line matters for more than tidiness: Void's own
`/usr/lib/dracut/dracut.conf.d/00-void.conf` adds `drm`, so a generic image
otherwise carries every GPU driver plus all firmware — measured at 229 MB,
74 GPU modules and 1536 firmware files for a 6.18 kernel. Since the LUKS
prompt only needs the console and the storage stack, dropping `drm` produces
a 76 MB image with `cryptsetup`, `dm-crypt`, virtio/NVMe drivers and the
microcode cpio intact. The console stays on the firmware framebuffer until
the real GPU driver loads from the root filesystem, which is usually
indistinguishable during boot; if a passphrase prompt ever failed to appear,
remove this one line before looking anywhere else.

A 1 GiB `/boot` then holds many kernel versions instead of filling after
about three. Void keeps old kernels until `vkpurge`, so run `vkpurge list`
after kernel updates rather than discovering the limit during a failed
`xbps-reconfigure`.

```sh
blkid -s UUID -o value /dev/vda3
blkid -s UUID -o value /dev/mapper/cryptroot
vim /etc/default/grub
```

Set the following line, replacing the placeholders with those two UUIDs in
the same order. Preserve any other kernel arguments you deliberately need.

```text
GRUB_CMDLINE_LINUX_DEFAULT="rd.luks.uuid=LUKS_UUID_HERE root=UUID=ROOT_UUID_HERE rd.luks.allow-discards"
```

`rd.luks.uuid=` is the dracut crypt-module parameter: it matches the LUKS2
container on `/dev/vda3`, prompts for the passphrase, and creates a mapping
named `luks-<uuid>`. `root=UUID=` identifies the ext4 filesystem inside that
mapping. Do **not** use mkinitcpio's `cryptdevice=` here, and do not add
`rd.lvm.vg` (there is no LVM) or `resume=` (hibernation is unsupported).
Leave `GRUB_ENABLE_CRYPTODISK` unset: `/boot` is outside encryption.

`rd.luks.allow-discards` opens the mapping with discard passthrough. Without
it dm-crypt silently drops every TRIM: `lsblk -D` reports a discard
granularity of `0B` and `fstrim` answers "the discard operation is not
supported", so a perfectly good SSD slowly fills with dead blocks. The cost
is that an attacker who can read the raw device learns which blocks are
unused, not their contents; on a laptop this is the usual trade and worth it.
Void has no fstrim timer by default, so also run `fstrim -v /` from cron or
by hand.

If the passphrase prompt must use a non-US console layout, add
`rd.vconsole.keymap=<layout>` to the same line. The default US layout needs
nothing.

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

Reconfiguring all packages runs Void's dracut kernel hook
(`/etc/kernel.d/post-install/20-initramfs`), which writes
`/boot/initramfs-<kernel-version>.img`. There is no fallback image and there
are no Arch-style presets. For later dracut configuration changes, reconfigure
each installed `linux<X>.<Y>` kernel package with
`xbps-reconfigure -f linux<X>.<Y>` (replace the placeholder with its actual
package name) rather than calling `dracut` by hand.

```sh
xbps-reconfigure -fa
grub-mkconfig -o /boot/grub/grub.cfg

cat /etc/crypttab
cat /etc/fstab
grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub
cat /etc/dracut.conf.d/10-crypt.conf
ls -lh /boot/vmlinuz* /boot/initramfs* /boot/grub/grub.cfg
xbps-alternatives -l -g initramfs
lsinitrd "$(ls -t /boot/initramfs-*.img | head -1)" | grep -m1 cryptsetup
grep -E 'linux.*(rd\.luks\.uuid|allow-discards)' /boot/grub/grub.cfg | head -3
```

The `lsinitrd` line is the check that matters. `cryptsetup` must appear in the
image; that is also where the ~76 MB size shows up. If it is missing, do not
reboot: the machine will drop to an emergency shell instead of prompting.

Do not reboot if package configuration, initramfs generation, or GRUB
installation failed. Ensure all UUID placeholders have been replaced and
that the root and swap partitions have not been confused.

## 9. Back in live environment: header backup and reboot

```sh
exit
umount -R /mnt
cryptsetup close cryptroot
```

Before rebooting, take a LUKS header backup onto a USB stick or another
machine. The container is now closed and the raw device is accessible:

```sh
cryptsetup luksHeaderBackup /dev/vda3 \
  --header-backup-file /path/to/usb/void-vda3-header.img
cryptsetup luksDump /path/to/usb/void-vda3-header.img
```

The dump must show the same `Version: 2` and `UUID`. This is the only undo
path for a corrupted header; without it a damaged header means the data is
gone, passphrase or not. Treat the file like the disk itself — it contains
key material — and keep it off the machine. Restoring it with
`cryptsetup luksHeaderRestore` also restores the UUID, so the kernel command
line stays valid.

```sh
reboot
```

Remove the live USB when appropriate. dracut prompts for the root LUKS
passphrase. Swap does not prompt for a password.

## 10. Installed system: verify

Log in as root for these checks:

```sh
lsblk -f
swapon --show
cryptsetup status cryptswap
findmnt /
findmnt /boot
lsblk -D -o NAME,DISC-GRAN,DISC-MAX
fstrim -v /
sv status dbus iwd chronyd
```

Expect a crypt mapping beneath partition 3 mounted at `/` — dracut names it
`luks-<uuid>` unless `rd.luks.name=` was added — and `cryptswap` beneath
partition 2 marked `[SWAP]`. `swapon` may show `/dev/dm-N`; use `lsblk` to
confirm that it is the encrypted mapping, not the raw partition.
`cryptsetup status cryptswap` must report `keysize: 512` and type `PLAIN`;
`lsblk -D` must show a non-zero discard granularity and `fstrim` must report
trimmed bytes. `0B` and "the discard operation is not supported" mean
`rd.luks.allow-discards` never reached the mapping — check `/proc/cmdline`.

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

## References

- [Void chroot installation](https://docs.voidlinux.org/installation/guides/chroot.html)
- [Void kernel and initramfs generators](https://docs.voidlinux.org/config/kernel.html)
- [dracut.cmdline(7)](https://man.voidlinux.org/dracut.cmdline.7)
- [dracut.conf(5)](https://man.voidlinux.org/dracut.conf.5)
- [Void dracut package and kernel hook](https://github.com/void-linux/void-packages/blob/master/srcpkgs/dracut/template)
- [dracut crypt module](https://github.com/dracutdevs/dracut/tree/master/modules.d/90crypt)
- [Void Linux base dependencies, including dracut](https://github.com/void-linux/void-packages/blob/master/srcpkgs/linux-base/template)
- [Void encryption guide](https://docs.voidlinux.org/installation/guides/fde.html)
  uses a different layout with encrypted `/boot` and LVM; its keyfile and
  GRUB cryptodisk steps do not apply here.
- [Void crypttab implementation](https://github.com/void-linux/void-runit/blob/master/crypt.awk)
- [Void runit services](https://docs.voidlinux.org/config/services/index.html)
- [Void IWD configuration](https://docs.voidlinux.org/config/network/iwd.html)
- [Live-image wpa_supplicant configuration](https://docs.voidlinux.org/config/network/wpa_supplicant.html)
- [Void date and time](https://docs.voidlinux.org/config/date-time.html)
- [Void firmware and microcode](https://docs.voidlinux.org/config/firmware.html)

Documentation checked 2026-12-10; dracut instructions checked 2026-12-10
against dracut-ng 112 (Void's current package) and the Void kernel hooks.
The dracut, GRUB and swap settings were boot-tested on a Void 6.18.67_1 UEFI
VM on 2026-12-10: dracut unlocked the LUKS2 root from `rd.luks.uuid=`, the
generic image measured 76 MB and contained `cryptsetup` with no `/etc/crypttab`
inside, `fstrim` trimmed 12 GiB through the mapping, and the random-key swap
opened as PLAIN AES-XTS-512. The install-from-scratch steps and an actual CPU
microcode update were not re-tested end to end.
