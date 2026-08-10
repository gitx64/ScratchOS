# 106: Texinfo

## Overview
The Texinfo package contains programs for reading, writing, and converting info pages.

## Before You Begin
- You must be inside the `chroot` environment.
- Sources for Texinfo-7.2 must be available.

## Procedure
1. Extract the sources:
   ```bash
   tar -xf texinfo-7.2.tar.xz
   cd texinfo-7.2
   ```
2. Configure for the system:
   ```bash
   ./configure --prefix=/usr
   ```
3. Build and install:
   ```bash
   make
   make install
   make TEXMF=/usr/share/texmf install-tex
   ```

## Verification
The `makeinfo`, `install-info`, and `info` programs are installed.

[⬅️ Previous Step](105-Tar-Native.md) | [🏠 Index](000-Index.md) | [Next Step ➡️](107-Vim.md)
