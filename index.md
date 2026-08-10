# Welcome to ScratchOS

**ScratchOS (SOS)** is a small, self-contained Linux distribution built entirely from source. This site is the accompanying handbook: a single, linear path that takes you from a plain Linux host to a working, bootable system that you compiled yourself.

No downloads of prebuilt binaries, no black boxes. Every tool, library, and service is built from its source code, in order, and explained as you go.

## What you will end up with

- A bootable Linux system named **ScratchOS**
- A kernel compiled specifically for your hardware
- The `systemd` init system managing your services
- A working knowledge of how every layer of a Linux system fits together

## How to use the handbook

The handbook is split into five parts. Work through them in order — each chapter builds on the previous one.

| Part | What it covers | Chapters |
| --- | --- | --- |
| **1. Preparation** | Host setup, partitions, and the build user | 001–011 |
| **2. Cross-Toolchain** | The cross-compiler and temporary tools | 012–026 |
| **3. Final Tools & Chroot** | Pass-2 toolchain and entering the chroot | 027–039 |
| **4. Native Base System** | Building the permanent system | 040–117 |
| **5. Configuration & Boot** | Networking, kernel, and bootloader | 118–131 |

Start here:

[**Open the handbook index**](Handbook/000-Index.md)

## Before you begin

You will need an existing Linux distribution as a host, at least 20–30 GB of free disk space on a dedicated partition, and a fair amount of patience — compiling a whole operating system takes time. The [introduction](Handbook/001-Introduction.md) has the full list of requirements.

---

Created and maintained by Astik Goswami.
