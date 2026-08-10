# 076: Gperf

## Overview
The Gperf package generates a perfect hash function from a key set.

## Before You Begin
- You must be inside the `chroot` environment.
- Sources for Gperf-3.3 must be available.

## Procedure
1. Extract the sources:
   ```bash
   tar -xf gperf-3.3.tar.gz
   cd gperf-3.3
   ```
2. Configure for the system:
   ```bash
   ./configure --prefix=/usr --docdir=/usr/share/doc/gperf-3.3
   ```
3. Build and install:
   ```bash
   make
   make install
   ```

## Verification
The `gperf` binary is installed in `/usr/bin`.

[⬅️ Previous Step](075-GDBM.md) | [🏠 Index](000-Index.md) | [Next Step ➡️](077-Expat.md)
