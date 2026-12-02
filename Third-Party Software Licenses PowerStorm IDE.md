# Third-Party Software Licenses: PowerStorm IDE

**PowerStorm IDE** 1.0.0 (Beta) **Last Updated:** December 2, 2026

## About This File

PowerStorm IDE would not be possible without the work of many open-source developers and communities. We thank everyone who builds and maintains the tools listed below.

PowerStorm IDE downloads the compilers and tools below automatically from their official hosting sites (such as GitHub or SourceForge) and starts them as **separate programs** (command-line processes). It does not link their code into the PowerStorm IDE program itself, and it does not modify them. Each tool stays under its own license, which is listed below. These tools are not included in the PowerStorm IDE installer, and each downloaded package comes with its own license and readme files. The license texts of the components that are included in the installer (such as the Java runtime, libraries, and fonts) are in the **LICENSES** folder in the installation folder. These licenses apply only to the respective tool, not to the PowerStorm IDE program, which is covered by the PowerStorm IDE EULA. Nothing in the EULA limits the rights these licenses give you.

All product names and trademarks belong to their respective owners. Their use here is only to identify the tools and does not mean the owners endorse PowerStorm IDE.

## 1. Compilers and Toolchains

### 1.1 Clangd (LLVM Project)

- **Used for:** C/C++ code completion, diagnostics, and navigation
- **License:** Apache License 2.0 with LLVM Exceptions
- **Copyright:** © LLVM Project Contributors
- **Website:** https://clangd.llvm.org and https://llvm.org

### 1.2 Arm GNU Toolchain

- **Used for:** compiling, assembling, linking, and debugging code for ARM microcontrollers (such as STM32)
- **Includes (main parts):** GCC, GNU Binutils, GDB, and the Newlib C library
- **Licenses:** GCC, Binutils, and GDB are under the GNU General Public License version 3 (GPLv3). The GCC runtime libraries (such as libgcc and libstdc++) are GPLv3 with the GCC Runtime Library Exception 3.1. Newlib is under several permissive, BSD-style licenses. See the license files inside the toolchain for the exact terms of each part.
- **Copyright:** © Free Software Foundation, Inc. and other contributors; toolchain packaged by Arm Limited
- **Website:** https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads

### 1.3 SDCC (Small Device C Compiler)

- **Used for:** compiling C code for 8-bit microcontrollers (such as 8051, STM8, and Z80 families)
- **Licenses:** The compiler is under the GNU GPL version 2 or later. Some parts (the preprocessor, assembler, and linker) are under GPLv3. The SDCC run-time libraries are under GPLv2 with a linking exception. Small utilities use the zlib/libpng license, and the Boost libraries used by the compiler are under the Boost Software License 1.0. Code produced by SDCC is not itself covered by these licenses.
- **Copyright:** © SDCC developers and contributors
- **Website:** https://sdcc.sourceforge.net

### 1.4 AVR-GCC and AVR-LibC

- **Used for:** compiling code for AVR microcontrollers (such as ATmega)
- **Licenses:** GCC and GNU Binutils are under GPLv3, with the GCC Runtime Library Exception 3.1 for the GCC runtime libraries. AVR-LibC is under a modified BSD license.
- **Copyright:** © Free Software Foundation, Inc. and other contributors; AVR-LibC © its authors
- **Website:** https://gcc.gnu.org and https://www.nongnu.org/avr-libc/

## 2. Java Runtime and UI Framework

PowerStorm IDE runs on the Java platform, and the Java runtime is included in the installer.

- **OpenJDK** (Java runtime): GNU General Public License version 2 with the Classpath Exception. © Oracle and/or its affiliates and other OpenJDK contributors. https://openjdk.org
- **OpenJFX / JavaFX** (user interface): GNU General Public License version 2 with the Classpath Exception. © Oracle and/or its affiliates and other OpenJFX contributors. https://openjfx.io

The Classpath Exception allows these to be used with applications under other licenses, such as PowerStorm IDE.

## 3. Other Open-Source Libraries and Fonts

PowerStorm IDE also includes other open-source libraries and fonts, for example under the MIT License, the Apache License 2.0, or the SIL Open Font License 1.1. They stay under their own licenses and are credited to their authors. Their license texts and copyright notices are included in the **LICENSES** folder in the installation folder.

## 4. Source Code of Open-Source Components

Some of the tools above are under licenses (such as the GNU GPL) that give you the right to receive their source code. The complete source code of these tools is available from their official projects:

- **Arm GNU Toolchain (GCC, Binutils, GDB, Newlib):** the source packages on https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads
- **GCC and GNU Binutils (including the AVR toolchain):** https://gcc.gnu.org and https://www.gnu.org/software/binutils/
- **SDCC:** https://sdcc.sourceforge.net
- **OpenJDK:** https://github.com/openjdk/jdk
- **OpenJFX / JavaFX:** https://github.com/openjdk/jfx
- **LLVM / Clangd:** https://github.com/llvm/llvm-project

You can also write to **support@powerstormide.com**, naming the tool and the version you use, and we will send you the source code or a link to it, free of charge. This offer is valid for at least three years from the date you received PowerStorm IDE.

## 5. Full License Texts

For the components included in the installer (such as the Java runtime, libraries, and fonts), the complete text of each license is in the **LICENSES** folder in the installation folder:

- GNU General Public License, version 2 (GPL-2.0)
- GNU General Public License, version 3 (GPL-3.0)
- GPLv2 with the Classpath Exception
- GCC Runtime Library Exception, version 3.1
- Apache License, version 2.0, with LLVM Exceptions
- BSD, MIT, zlib, and Boost licenses of the tools listed above
- SIL Open Font License 1.1 and Creative Commons Attribution 4.0, where used

## 6. Firmware You Build

The programs and firmware you create with PowerStorm IDE belong to you. They may contain parts of C runtime libraries from the toolchains above (for example Newlib, libgcc, AVR-LibC, or the SDCC libraries). Those libraries have their own licenses, which are permissive or come with a runtime or linking exception. If you distribute your firmware, check the license of the libraries your project links, because some require you to keep a copyright notice.

## 7. Contact

For questions about this file or to report a missing credit, write to **support@powerstormide.com**.
