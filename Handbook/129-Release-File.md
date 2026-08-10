# 129: Release-File

## Overview
The `/etc/sos-release` file (and `/etc/os-release`) contains information that identifies the operating system.

## Before You Begin
- You must be inside the `chroot` environment.

## Procedure
1. Create the `/etc/sos-release` file:
   ```bash
   cat > /etc/sos-release << "EOF"
   DISTRIB_ID="ScratchOS"
   DISTRIB_RELEASE="13.0"
   DISTRIB_CODENAME="Initial"
   DISTRIB_DESCRIPTION="ScratchOS 13.0 (systemd)"
   EOF
   ```
2. Create the standard `/etc/os-release` file:
   ```bash
   cat > /etc/os-release << "EOF"
   NAME="ScratchOS"
   VERSION="13.0"
   ID=sos
   PRETTY_NAME="ScratchOS 13.0"
   VERSION_CODENAME="initial"
   EOF
   ```

## Verification
The system is properly identified as ScratchOS.

[⬅️ Previous Step](128-GRUB-Setup.md) | [🏠 Index](000-Index.md) | [Next Step ➡️](130-Final-Cleanup.md)
