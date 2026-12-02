# Third-Party Software Licenses: PowerStorm IDE

**PowerStorm IDE** 1.0.0 (Beta) **Last Updated:** November 29, 2026

*Note: Text in \[square brackets\] must be replaced with your real details before publishing. The "Developer ke liye notes" section at the end is for you only: delete it.*

## About This File

PowerStorm IDE would not be possible without the work of many open-source developers and communities. We thank everyone who builds and maintains the tools listed below.

PowerStorm IDE starts most of these tools as **separate programs** (command-line processes). It does not link their code into the PowerStorm IDE program itself, and **\[it does not modify them: confirm this is true for every tool\]**. Each tool stays under its own license, which is listed below and included in full in the **LICENSES** folder in the installation folder. These licenses apply only to the respective tool, not to the PowerStorm IDE program, which is covered by the PowerStorm IDE EULA. Nothing in the EULA limits the rights these licenses give you.

All product names and trademarks belong to their respective owners. Their use here is only to identify the tools and does not mean the owners endorse PowerStorm IDE.

## 1. Compilers and Toolchains

### 1.1 Clangd (LLVM Project)

- **Used for:** C/C++ code completion, diagnostics, and navigation
- **License:** Apache License 2.0 with LLVM Exceptions
- **Copyright:** © LLVM Project Contributors
- **Website:** https://clangd.llvm.org and https://llvm.org

### 1.2 Arm GNU Toolchain (arm-none-eabi-gcc)

- **Used for:** compiling, assembling, linking, and debugging code for ARM microcontrollers (such as STM32)
- **Includes (main parts):** GCC, GNU Binutils, GDB, and the Newlib C library
- **Licenses:** GCC, Binutils, and GDB are under the GNU General Public License version 3 (GPLv3). The GCC runtime libraries (such as libgcc and libstdc++) are GPLv3 with the GCC Runtime Library Exception 3.1. Newlib is under several permissive, BSD-style licenses. See the license files inside the toolchain for the exact terms of each part.
- **Copyright:** © Free Software Foundation, Inc. and other contributors; toolchain packaged by Arm Limited
- **Version shipped:** \[e.g. 13.3.Rel1\]
- **Website:** https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads

### 1.3 SDCC (Small Device C Compiler)

- **Used for:** compiling C code for 8-bit microcontrollers (such as 8051, STM8, and Z80 families)
- **Licenses:** The compiler is under the GNU GPL version 2 or later. Some parts (the preprocessor, assembler, and linker) are under GPLv3. The SDCC run-time libraries are under GPLv2 with a linking exception. Small utilities use the zlib/libpng license, and the Boost libraries used by the compiler are under the Boost Software License 1.0. Code produced by SDCC is not itself covered by these licenses.
- **Copyright:** © SDCC developers and contributors
- **Version shipped:** \[e.g. 4.4.0\]
- **PIC device libraries (non-free):** \[Not included / include only if you ship them and their license allows it\]
- **Website:** https://sdcc.sourceforge.net

### 1.4 AVR-GCC and AVR-LibC

- **Used for:** compiling code for AVR microcontrollers (such as ATmega)
- **Licenses:** GCC and GNU Binutils are under GPLv3, with the GCC Runtime Library Exception 3.1 for the GCC runtime libraries. AVR-LibC is under a modified BSD license.
- **Copyright:** © Free Software Foundation, Inc. and other contributors; AVR-LibC © its authors
- **Build provided by:** \[name of the package/build you ship, e.g. Microchip AVR toolchain or a community build\]
- **Version shipped:** \[version\]
- **Website:** https://gcc.gnu.org and https://www.nongnu.org/avr-libc/

### 1.5 RISC-V GNU Toolchain

- **Used for:** compiling, assembling, linking, and debugging code for RISC-V microcontrollers
- **Includes (main parts):** GCC, GNU Binutils, GDB, and the Newlib C library
- **Licenses:** GCC, Binutils, and GDB are under GPLv3. The GCC runtime libraries are GPLv3 with the GCC Runtime Library Exception 3.1. Newlib is under several permissive, BSD-style licenses.
- **Copyright:** © Free Software Foundation, Inc. and other contributors
- **Build provided by:** \[name of the package/build you ship\]
- **Version shipped:** \[version\]
- **Website:** https://github.com/riscv-collab/riscv-gnu-toolchain

### 1.6 Other Tools

*Copy this block once for each additional tool you ship (for example OpenOCD, GNU Make, avrdude, or a flashing tool). Delete this block if there are none.*

- **Tool:** \[name and version\]
- **Used for:** \[what it does in PowerStorm IDE\]
- **License:** \[exact license name and version\]
- **Copyright:** © \[copyright holder\]
- **Website:** \[official URL\]

## 2. Java Runtime and UI Framework

PowerStorm IDE runs on the Java platform.

- **OpenJDK** (Java runtime) \[build provider and version, e.g. Eclipse Temurin 21\]: GNU General Public License version 2 with the Classpath Exception. © Oracle and/or its affiliates and other OpenJDK contributors. https://openjdk.org
- **OpenJFX / JavaFX** (user interface) \[version\]: GNU General Public License version 2 with the Classpath Exception. © Oracle and/or its affiliates and other OpenJFX contributors. https://openjfx.io

The Classpath Exception allows these to be used with applications under other licenses, such as PowerStorm IDE.

## 3. Libraries Inside PowerStorm IDE

*Fill this from your build's dependency list (for example `mvn dependency:list` or `gradle dependencies`). One line per library. Delete the example lines.*

| Library | Version | License | Copyright |
| --- | --- | --- | --- |
| \[example: Gson\] | \[2.10.1\] | \[Apache License 2.0\] | \[© Google Inc.\] |
| \[library\] | \[version\] | \[license\] | \[copyright holder\] |

## 4. Icons and Fonts

*List only what PowerStorm IDE really uses. Delete the lines you do not use.*

- **Font Awesome Free** \[version\]: icons under Creative Commons Attribution 4.0 (CC BY 4.0), fonts under the SIL Open Font License 1.1, code under the MIT License. © Fonticons, Inc. https://fontawesome.com
- **Material Icons / Material Symbols** (Google): Apache License 2.0. © Google LLC. https://fonts.google.com/icons
- **\[Font or icon name\]**: \[license\]. © \[copyright holder\]. \[URL\]

## 5. Source Code of Open-Source Components

Some of the tools above are under licenses (such as the GNU GPL) that give you the right to receive their source code. For every such tool shipped with PowerStorm IDE, you can get the complete corresponding source code for the exact version we ship:

- **Online:** \[exact download URL(s) of the source for each version you ship, one per tool\]
- **By email:** write to **\[your real email\]** and we will send you the source code, or a link to it, free of charge. This offer is valid for at least three years from the date you received PowerStorm IDE.

## 6. Full License Texts

The complete text of each license is in the **LICENSES** folder in the installation folder:

- GNU General Public License, version 2 (GPL-2.0)
- GNU General Public License, version 3 (GPL-3.0)
- GPLv2 with the Classpath Exception
- GCC Runtime Library Exception, version 3.1
- Apache License, version 2.0, with LLVM Exceptions
- BSD, MIT, zlib, and Boost licenses of the tools listed above
- SIL Open Font License 1.1 and Creative Commons Attribution 4.0 (if used)

## 7. Firmware You Build

The programs and firmware you create with PowerStorm IDE belong to you. They may contain parts of C runtime libraries from the toolchains above (for example Newlib, libgcc, AVR-LibC, or the SDCC libraries). Those libraries have their own licenses, which are permissive or come with a runtime or linking exception. If you distribute your firmware, check the license of the libraries your project links, because some require you to keep a copyright notice.

## 8. Contact

For questions about this file or to report a missing credit, write to **\[your real email\]**.

---

## Developer ke liye notes (publish se pehle hata dein)

1. **"risv4" ko maine RISC-V samjha hai.** Agar wo kuch aur hai to Section 1.5 sahi karein.
2. **"Aur bhi baki tools":** Jo bhi tool aap installer mein dete ho (OpenOCD, make, avrdude, ST-Link/CubeProgrammer, GDB, etc.) unka alag entry Section 1.6 ke template se banayein. Sirf wahi likhein jo sach mein ship karte ho, aur har ek ka exact license uski apni LICENSE/COPYING file se dekhein.
3. **Brackets bharein:** har tool ka version aur build provider, Java ka build (Temurin, Zulu, etc.), email, aur source ke URLs. Source ka URL us **exact version** ka hona chahiye jo aap ship karte ho. Sirf website ka homepage kaafi nahi hai.
4. **Section 3 aur 4 aapki build se bharein:** Maven/Gradle ki dependency list se saari Java libraries aur jo icons/fonts sach mein use hue hain.
5. **LICENSES folder banayein:** Section 6 mein jo texts likhe hain, unki poori files installer mein rakhein. Ye sab usi tool ke zip/package mein pehle se hote hain (COPYING, LICENSE files).
6. **"Unmodified" confirm karein:** Agar aapne kisi tool mein koi bhi change kiya hai (patch, rebuild, config ke bahar ka kuch), to GPL ke hisaab se wo changed source dena padega, aur upar ka "does not modify" wala hissa badalna padega.
7. **"Alag program ke taur par chalana" tabhi sach hai** jab IDE un tools ko command-line process ki tarah start kare, unki library apne code mein link na kare. Aapne bataya hai ki aisa hi hai, bas ye hamesha aisa hi rakhein.
8. **SDCC ke PIC non-free libraries:** Agar aap `--use-non-free` ya PIC support ship karte ho, to unka license alag hai aur GPL se alag treat hota hai. Na ho to Section 1.3 mein "Not included" rakhein.
9. **Sab licenses version ke hisaab se badal sakte hain.** Jo likha hai wo general hai; apne bundled version ki license file se ek baar match zaroor karein.
10. Main lawyer nahi hoon, ye legal advice nahi hai.
