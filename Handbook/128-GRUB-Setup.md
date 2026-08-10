# 128: GRUB-Setup

## Overview
The GRUB (GRand Unified Bootloader) is used to load the Linux kernel into memory and start the operating system.

## Before You Begin
- The Linux kernel must be installed in `/boot`.
- You must know the device name of your boot disk (e.g., `/dev/sdb`).
- You must be inside the `chroot` environment.
- Sources for GRUB-2.14 must be available.

## Procedure
1. Extract the sources and build GRUB:
   ```bash
   tar -xf grub-2.14.tar.xz
   cd grub-2.14
   ```
2. Configure for the system:
   ```bash
   ./configure --prefix=/usr          \
               --sysconfdir=/etc      \
               --disable-efiemu       \
               --disable-werror
   ```
3. Build and install:
   ```bash
   make
   make install
   ```
4. Move the bash completion script to its proper location:
   ```bash
   mv -v /etc/bash_completion.d/grub /usr/share/bash-completion/completions
   ```
5. Install GRUB to the boot sector of your disk:
   ```bash
   grub-install /dev/sdb
   ```
6. Create the GRUB configuration file:
   ```bash
   cat > /boot/grub/grub.cfg << "EOF"
   # Begin /boot/grub/grub.cfg
   set default=0
   set timeout=5

   insmod ext2
   set root=(hd0,1)

   menuentry "ScratchOS 13.0 (systemd)" {
           linux   /boot/vmlinuz-6.18.10-sos root=/dev/sdb1 ro
   }
   EOF
   ```

## Verification
The GRUB bootloader is configured, allowing ScratchOS to be selected at startup.

[⬅️ Previous Step](127-Linux-Kernel.md) | [🏠 Index](000-Index.md) | [Next Step ➡️](129-Release-File.md)
