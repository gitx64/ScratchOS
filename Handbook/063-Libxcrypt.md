# 063: Libxcrypt

## Overview
The Libxcrypt package contains a modern library for one-way hashing of passwords.

## Before You Begin
- You must be inside the `chroot` environment.
- Sources for Libxcrypt-4.5.2 must be available.

## Procedure
1. Extract the sources:
   ```bash
   tar -xf libxcrypt-4.5.2.tar.xz
   cd libxcrypt-4.5.2
   ```
2. Configure for the system:
   ```bash
   ./configure --prefix=/usr                \
               --enable-hashes=strong,glibc \
               --enable-obsolete-api=no     \
               --disable-static             \
               --disable-werror
   ```
3. Build and install:
   ```bash
   make
   make install
   ```

## Verification
The `libcrypt` shared library is installed in `/usr/lib`.

[⬅️ Previous Step](062-Libcap.md) | [🏠 Index](000-Index.md) | [Next Step ➡️](064-Shadow.md)
