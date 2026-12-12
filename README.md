<div align="center">

# PowerStorm IDE

**A high-performance C/C++ IDE for microcontroller and embedded systems development**

[![Status](https://img.shields.io/badge/Status-Beta-orange.svg)](https://powerstormide.com)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6.svg)](https://powerstormide.com)
[![License](https://img.shields.io/badge/License-Proprietary-blue.svg)](#license)
[![MCU Support](https://img.shields.io/badge/MCU%20Support-12%2C000%2B-brightgreen.svg)](#key-features)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/your-username)

[Website](https://powerstormide.com) | [Download](../../releases) | [Report an Issue](../../issues) | [Support](mailto:support@powerstormide.com)

</div>

---

## Overview

PowerStorm IDE is an easy-to-use C/C++ IDE for microcontroller and embedded programming. Whether you are a student writing your first firmware, a hobbyist building a hardware project, or an independent developer working on real products, PowerStorm lets you install, create a project and start coding in minutes, with no complicated setup.

Everything you need is included: compilers, smart code suggestions, live error checking and a simple build system. PowerStorm supports 12,000+ microcontrollers, including popular families such as 8051, STM32 and AVR, so you can spend your time on your code instead of configuration.



<div align="center">
  <img width="850" alt="PowerStorm IDE Workspace" src="https://github.com/user-attachments/assets/27abcb41-a137-45e3-952a-b68ea6468c93" />
  <br>
  <sub><em>PowerStorm IDE workspace
</em></sub>
</div>

## Key Features

### Build System and Toolchain

| Capability | Description |
|---|---|
| Broad MCU support | Support for 12,000+ microcontrollers |
| Zero-configuration setup | Toolchains are bundled; no manual installation or path configuration |
| Fast builds | Optimized build pipeline with automatic dependency resolution |
| Declarative build system | Project builds are described in a single `power.build` file |
| Project templates | One-click project creation with ready-to-use board templates |
| Integrated terminal | Run commands without leaving the IDE |

### Code Intelligence and Editing

- **LSP-powered auto-complete** for C, C++, and Assembly
- **Live diagnostics** for errors and warnings, with a floating indicator showing real-time counts
- **Syntax highlighting**: semantic highlighting for C/C++ and lexer-based highlighting for other supported languages
- **Code formatting** in one step (`Alt + Shift + F`)
- **Context-aware auto-indentation** for C/C++ and Assembly
- **Smart editing**: auto-pairing, smart skip, and smart backspace
- **Code snippets** and **Find and Replace**

### User Interface

- Minimal, distraction-free dark theme (Electric Blue)
- Active line highlighting and dynamic line numbers
- Editor zoom (`Ctrl + Scroll`)
- Live preferences and dynamic system font selection
- Real-time cursor position display (line and column)

### Reliability and File Handling

- Large-file protection (1 MB threshold) with asynchronous file loading
- Automatic cleanup of tabs for deleted files
- Automatic encoding detection
- LF/CRLF line-ending switcher
- Lightweight resource footprint

## Installation

1. Open the [Releases](../../releases) page.
2. Download the latest Windows installer (`.exe`).
3. Run the installer and launch PowerStorm IDE.
4. Create a new project, select your target board, and begin development.

PowerStorm IDE is also available through the Microsoft Store.

## Release Status

PowerStorm IDE is currently in **Beta**. Features and behavior may change between releases.

- Bug reports and feature requests: [GitHub Issues](../../issues)
- Release notifications: Star or watch this repository
- Support: [support@powerstormide.com](mailto:support@powerstormide.com)

## Privacy

The Beta release does not collect personal data. See the [Privacy Policy](https://github.com/hi-neeraj/PowerStorm-IDE/blob/main/Privacy-Policy.md) for details.

## Third-Party Software

PowerStorm IDE bundles open-source components, including Clangd and the Arm GNU, AVR-GCC and SDCC toolchains. Each is executed as a separate program and remains under its own license. Full attributions and license texts are provided in [`THIRD-PARTY-LICENSES`](Third-Party-Software-Licenses.md).

## Support Development

PowerStorm IDE is independently built and maintained as a free tool for students, hobbyists, and embedded developers. If it saves you time on your projects, consider supporting its ongoing development:

[![Buy Me a Coffee](https://www.buymeacoffee.com/assets/img/custom_images/yellow_img.png)](https://www.buymeacoffee.com/your-username)

## License

PowerStorm IDE is proprietary software, governed by the End User License Agreement (EULA) distributed with the installer.

---

<div align="center">

Developed and maintained by **Neeraj Kumar**

Copyright (c) 2026 Neeraj Kumar. All rights reserved.

</div>
