# 049: Readline

## Overview
The Readline package is a set of libraries that offer command-line editing and history capabilities.

## Before You Begin
- You must be inside the `chroot` environment.
- Sources for Readline-8.3 must be available.

## Procedure
1. Extract the sources:
   ```bash
   tar -xf readline-8.3.tar.gz
   cd readline-8.3
   ```
2. Reinstalling Readline will move the old libraries to `<libraryname>.old`. In some cases this can trigger a linking bug in `ldconfig`, so prevent it with these two seds:
   ```bash
   sed -i '/MV.*old/d' Makefile.in
   sed -i '/{OLDSUFF}/c:' support/shlib-install
   ```
3. Prevent hard-coded library search paths (rpath) from being baked into the shared libraries:
   ```bash
   sed -i 's/-Wl,-rpath,[^ ]*//' support/shobj-conf
   ```
4. Apply a fix reported upstream for this exact release:
   ```bash
   sed -e '270a\
   else\
   chars_avail = 1;' \
       -e '288i\ result = -1;' \
       -i.orig input.c
   ```
5. Configure for the system:
   ```bash
   ./configure --prefix=/usr    \
               --disable-static \
               --with-curses    \
               --docdir=/usr/share/doc/readline-8.3
   ```
   The `--with-curses` option tells Readline to find the termcap functions in the curses library instead of a separate termcap library, which produces the correct `readline.pc` file.
6. Build and install:
   ```bash
   make SHLIB_LIBS="-lncursesw"
   make SHLIB_LIBS="-lncursesw" install
   ```

## Verification
The Readline library is installed in `/usr/lib`, and `/usr/include/readline` contains the headers.

[⬅️ Previous Step](048-File-Native.md) | [🏠 Index](000-Index.md) | [Next Step ➡️](050-M4-Native.md)
