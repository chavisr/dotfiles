# Void Linux: encrypted root and swap

Fresh installation using the Void x86_64 **glibc** live image, UEFI, GRUB,
runit, and ext4. No LVM. Swap uses a new random key at each boot: normal
sleep works, but **hibernation is not supported**.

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

## 5. Inside chroot: encrypted swap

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
vim /etc/fstab
```

Add exactly one swap entry, removing any old swap entry:

```text
/dev/mapper/cryptswap none swap defaults 0 0
```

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

Replace the active `HOOKS` line with:

```sh
HOOKS=(base udev microcode modconf keyboard keymap consolefont block encrypt filesystems fsck)
```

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
GRUB_CMDLINE_LINUX_DEFAULT="cryptdevice=UUID=LUKS_UUID_HERE:cryptroot root=UUID=ROOT_UUID_HERE"
```

The `encrypt` hook uses `cryptdevice=` to open the LUKS container as
`/dev/mapper/cryptroot`; `root=UUID=` identifies the ext4 filesystem inside it.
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
grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub
ls -lh /boot/vmlinuz* /boot/initramfs* /boot/grub/grub.cfg
xbps-alternatives -l -g initramfs
grep '^HOOKS=' /etc/mkinitcpio.conf
grep -E 'linux.*cryptdevice=UUID=' /boot/grub/grub.cfg
```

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
sv status dbus iwd chronyd
```

Expect a crypt mapping beneath partition 3 mounted at `/`, and `cryptswap`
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

Documentation checked 2026-09-29; mkinitcpio instructions checked 2026-09-30.
This guide has not been boot-tested on a fresh Void installation.
