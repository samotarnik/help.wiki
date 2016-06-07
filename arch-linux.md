## terminology
* UEFI ... Unified Extensible Firmware Interface, a new model for the interface between operating systems and firmware. It provides a standard environment for booting an operating system and running pre-boot applications.
* ESP ... EFI System Partition


## installation
```bash

# base guide
# https://wiki.archlinux.org/index.php/installation_guide#Installation
#
# some steps from
# https://fogelholk.io/installing-arch-with-lvm-on-luks-and-btrfs/

# keyboard layout -- skip, US by default

# increase console font size
ls -la /usr/share/kbd/consolefonts
setfont latarcyrheb-sun32

# set hostname
hostnamectl set-hostname wintermute

# networking
ping www.google.com
dhcpcd
dhcpcd eth0
ping www.google.com

# timesync and ntp
timedatectl status
timedatectl set-ntp true

#
# disk partitions
#

# wipe potential partitions w/ e.g. parted
parted /dev/nvme0n1

# wipe entire disk with random numbers
# https://wiki.archlinux.org/index.php/Dm-crypt/Drive_preparation#dm-crypt_wipe_on_an_empty_disk_or_partition
cryptsetup open --type plain /dev/nvme0n1 container --key-file /dev/random
fdisk -l
dd bs=1M if=/dev/zero of=/dev/mapper/container status=progress
cryptsetup luksClose container

# create 2 partitions as in:
# https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system#Btrfs_subvolumes_with_swap
# one for efi boot, one as system

gdisk /dev/nvme0n1

n (Add a new partition)
Partition number 1
First sector 2048 (default)
Last sector +512M
Hex code EF00

n (Add a new partition)
Partition number 2
First sector 1050624 (default)
Last sector (press Enter to use remaining disk)
Hex code 8300

w
Y


# crypted btrfs on p2
cryptsetup -y -v luksFormat /dev/nvme0n1p2
cryptsetup open /dev/nvme0n1p2 cryptroot
mkfs -t btrfs -L one /dev/mapper/cryptroot
mount -t btrfs -o compress=lzo /dev/mapper/cryptroot /mnt

# check that the mapping works as suggested by manual

# create subvolumes
btrfs subvolume create /mnt/@
btrfs subvolume create /mnt/@snapshots
btrfs subvolume create /mnt/@home

# mount subvolumes
umount /mnt
mount -o compress=lzo,subvol=@ /dev/mapper/cryptroot /mnt
mkdir -p /mnt/home
mount -o compress=lzo,subvol=@home /dev/mapper/cryptroot /mnt/home
mkdir -p /mnt/.snapshots
mount -o compress=lzo,subvol=@snapshots /dev/mapper/cryptroot /mnt/.snapshots

# exclude pacman packages
mkdir -p /mnt/var/cache/pacman
btrfs subvolume create /mnt/var/cache/pacman/pkg

# mount EFI partition
mkfs.fat -F32 /dev/nvme0n1p1
mkdir -p /mnt/boot/efi
mount /dev/nvme0n1p1 /mnt/boot/efi

# continue w/ base
pacstrap /mnt base btrfs-progs vim sudo zsh zsh-completions grml-zsh-config

# next steps
genfstab -p /mnt >> /mnt/etc/fstab
arch-chroot /mnt /bin/zsh

# hostname
echo wintermute > /etc/hostname

# timezone
ln -s /usr/share/zoneinfo/Europe/Ljubljana /etc/localtime

# locale
# Uncomment the needed locales in /etc/locale.gen
vim /etc/locale.gen

# then generate them with
locale-gen
echo LANG=en_US.UTF-8 > /etc/locale.conf

# networking?


# add stuff to /etc/mkinitcpio.conf
HOOKS="... encrypt ... filesystems ..."
BINARIES="/usr/bin/btrfsck"

# Create a new initial RAM disk with:
mkinitcpio -p linux

# set root password
passwd

# check efi vars are present
efivar -l

# install bootloader
bootctl --path=/mnt/boot/efi install

# configure bootloader


Ctrl+D
umount -R /mnt
reboot



```