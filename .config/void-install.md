# Void Linux — encrypted install notes (LUKS2, EFI stub, no LVM)

## 1. Partition and encrypt (live ISO)

```bash
wipefs -a /dev/nvme0n1       # remove old partition table/signatures
blkdiscard -f /dev/nvme0n1   # optional: TRIM whole SSD (NVMe only)
cfdisk /dev/nvme0n1
# GPT layout:
#   p1  EFI System         1G
#   p2  Linux filesystem   remainder

cryptsetup luksFormat --type luks2 /dev/nvme0n1p2   # type YES, set passphrase
cryptsetup open /dev/nvme0n1p2 cryptroot

mkfs.ext4 /dev/mapper/cryptroot
mkfs.vfat -F32 /dev/nvme0n1p1

mount /dev/mapper/cryptroot /mnt
mkdir -p /mnt/boot
mount /dev/nvme0n1p1 /mnt/boot
```

## 2. Install base system (live ISO)

```bash
mkdir -p /mnt/var/db/xbps/keys
cp /var/db/xbps/keys/* /mnt/var/db/xbps/keys/

xbps-install -Sy -R https://repo-default.voidlinux.org/current -r /mnt \
  base-system cryptsetup efibootmgr

xgenfstab -U /mnt > /mnt/etc/fstab
cat /mnt/etc/fstab          # verify root and /boot entries
```

`base-system` pulls in `linux` and `dracut`; `cryptsetup` provides the
initramfs crypt module.

## 3. Configure the installation (inside chroot)

```bash
xchroot /mnt /bin/bash
```

### Account and hostname

```bash
passwd root

NEW_HOST=void               # change me
echo "$NEW_HOST" > /etc/hostname

# Optional regular sudo user
# useradd -m -s /bin/bash -G wheel <user>
# passwd <user>
# visudo                    # ensure %wheel is enabled
```

### Locale

```bash
echo 'LANG=en_US.UTF-8' > /etc/locale.conf
echo 'en_US.UTF-8 UTF-8' >> /etc/default/libc-locales
xbps-reconfigure -f glibc-locales
```

### Timezone / clock (optional)

```bash
ln -sf /usr/share/zoneinfo/<Region>/<City> /etc/localtime
hwclock --systohc
```

### Boot entry / initramfs

```bash
# blkid on the LUKS partition returns the LUKS container UUID.
UUID=$(blkid -s UUID -o value /dev/nvme0n1p2)

cat > /etc/default/efibootmgr-kernel-hook <<EOF
MODIFY_EFI_ENTRIES=1
OPTIONS="rd.luks.uuid=$UUID root=/dev/mapper/luks-$UUID loglevel=4"
DISK="/dev/nvme0n1"
PART=1
EOF
```

`/dev/mapper/cryptroot` is only the install-time mapper name; dracut
creates `/dev/mapper/luks-<LUKS-UUID>` at boot, hence the `root=` option.

```bash
xbps-reconfigure -fa        # rebuild initramfs + run efibootmgr hook
efibootmgr -v               # find BootXXXX for "Void Linux with kernel ..."
```

The hook creates the entry but restores the old `BootOrder`, so put the
Void entry first manually, keeping any fallback entries after it:

```bash
efibootmgr -o XXXX,YYYY,ZZZZ   # e.g. 0000,001F,0020,...
```

### Finish

```bash
exit
umount -R /mnt
cryptsetup close cryptroot     # optional
reboot
```

Remove the installation medium when prompted. First boot will ask for
the LUKS passphrase.
