# 042: Iana-Etc

## Overview
The Iana-Etc package provides data for network services and protocols.

## Before You Begin
- You must be inside the `chroot` environment.
- Sources for Iana-Etc-20260202 must be available.

## Procedure
1. Extract the sources:
   ```bash
   tar -xf iana-etc-20260202.tar.gz
   cd iana-etc-20260202
   ```
2. Install the data:
   ```bash
   cp services protocols /etc
   ```

## Verification
The `/etc/services` and `/etc/protocols` files are in place.

[⬅️ Previous Step](041-Man-pages.md) | [🏠 Index](000-Index.md) | [Next Step ➡️](043-Glibc-Native.md)
