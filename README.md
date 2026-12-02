<div align="center">

# PowerStorm IDE

**A high-performance, zero-configuration C/C++ IDE for microcontroller and embedded systems development**

[![Status](https://img.shields.io/badge/Status-Beta-orange.svg)](https://powerstormide.com)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6.svg)](https://powerstormide.com)
[![License](https://img.shields.io/badge/License-Proprietary-blue.svg)](#license)
[![MCU Support](https://img.shields.io/badge/MCU%20Support-12%2C000%2B-brightgreen.svg)](#key-features)

[Website](https://powerstormide.com) | [Download](../../releases) | [Report an Issue](../../issues) | [Support](mailto:support@powerstormide.com)

</div>

---

## Overview

PowerStorm IDE is a purpose-built development environment for embedded C/C++ engineers. It removes toolchain configuration overhead and interface clutter, so teams can move from project creation to running firmware with minimal setup.

The IDE bundles the required toolchains, provides language-server-powered code intelligence, and uses a declarative build system, supporting more than 12,000 microcontrollers out of the box.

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

PowerStorm IDE runs locally on your machine. The Beta release does not collect personal data. See the [Privacy Policy](https://powerstormide.com) for details.

## Third-Party Software

PowerStorm IDE bundles open-source components, including Clangd and the Arm GNU, AVR-GCC, SDCC, and RISC-V toolchains. Each is executed as a separate program and remains under its own license. Full attributions and license texts are provided in [`THIRD-PARTY-LICENSES`](THIRD-PARTY-LICENSES).

## License

PowerStorm IDE is proprietary software, governed by the End User License Agreement (EULA) distributed with the installer.

---

<div align="center">

Developed and maintained by **Neeraj Kumar**

Copyright (c) 2026. All rights reserved.

</div>
