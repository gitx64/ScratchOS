# 120: Managing-Devices

## Overview
This chapter provides an overview of how devices are managed in ScratchOS using `udev` and the kernel.

## Before You Begin
- You must be inside the `chroot` environment.

## Procedure
In ScratchOS, device management is handled by `systemd-udevd`. This daemon listens for kernel events and creates or removes device nodes in the `/dev` directory accordingly.

Most devices are handled automatically. However, if you have specific hardware that requires custom rules, they can be placed in `/etc/udev/rules.d/`.

## Verification
An understanding of how the system handles hardware devices.

[⬅️ Previous Step](119-Hosts-File.md) | [🏠 Index](000-Index.md) | [Next Step ➡️](121-System-Clock.md)
