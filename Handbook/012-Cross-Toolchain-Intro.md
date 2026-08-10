# 012: Cross-Toolchain Introduction

## Overview
This is where the real work begins. Over the next few chapters we will build a cross-toolchain: a set of tools that runs on your host machine but produces code for the ScratchOS target system. Because a cross-compiler does not depend on anything from the host, the resulting system is clean and self-contained.

## Before You Begin
- You must have completed the host preparation and directory layout.
- The `sos` user must be created, and you must be logged in as `sos`.
- The `$SOS` environment variable must be set.

## Procedure
1. First, set the target triplet that describes the system we are building for. This is used by every cross-compilation command in the coming chapters:
   ```bash
   export SOS_TARGET=$(uname -m)-sos-linux-gnu
   ```
   *Note: if you open a new shell session, re-export both `$SOS` and `$SOS_TARGET` before continuing.*

2. In this phase, we will build several key components:
   1. **Binutils (Pass 1)**: The linker and assembler for the cross-toolchain.
   2. **GCC (Pass 1)**: The initial cross-compiler.
   3. **Linux API Headers**: The interface between the compiler and the kernel.
   4. **Glibc**: The core C library of the system.
   5. **Libstdc++ (Pass 1)**: The standard C++ library.

The cross-toolchain will live in `$SOS/tools`, separate from both the host system and the final ScratchOS installation. It will be used to build the temporary tools in the next phase.

## Verification
A set of cross-compilation tools installed in `$SOS/tools`, ready to build the rest of the system.

[⬅️ Previous Step](011-Initial-Ownership.md) | [🏠 Index](000-Index.md) | [Next Step ➡️](013-Binutils-Pass-1.md)
