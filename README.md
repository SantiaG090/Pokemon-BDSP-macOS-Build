# Pokémon BDSP macOS Build

![Platform](https://img.shields.io/badge/Platform-macOS-black)
![Architecture](https://img.shields.io/badge/Architecture-ARM64-blue)
![Graphics](https://img.shields.io/badge/Graphics-Metal-purple)
![Hardware](https://img.shields.io/badge/Hardware-Apple_M4-red)
![Status](https://img.shields.io/badge/Status-Locally_Tested-success)
[![Engineering Validation](https://github.com/SantiaG090/Pokemon-BDSP-macOS-Build/actions/workflows/validate.yml/badge.svg)](https://github.com/SantiaG090/Pokemon-BDSP-macOS-Build/actions/workflows/validate.yml)

## Overview

An independent engineering project focused on native runtime
integration, automation, technical validation and macOS
application packaging for Pokémon Shining Pearl.

Part of the Apple Silicon Gaming Lab initiative.

## Original Project

This project builds upon NXNative, developed by seedds.

- Upstream: https://github.com/seedds/nxnative
- Original developer: seedds
- Upstream license: MIT
- Copyright (c) 2026 seedds
- Local source revision inspected: 79fd89b

The underlying native execution technology was developed
by the upstream project, not by this repository's author.

## Engineering Contributions

- Apple Silicon compatibility testing.
- Local build workflow integration.
- Native ARM64 runtime validation.
- Metal graphics integration.
- Shader compilation and caching workflow.
- macOS runtime configuration.
- Application packaging and launcher automation.
- Technical documentation and troubleshooting.

## Testing Environment

| Component | Specification |
|---|---|
| Computer | MacBook Pro |
| Processor | Apple M4 |
| CPU | 10 cores |
| Unified memory | 16 GB |
| Architecture | ARM64 |
| Graphics API | Metal |
| Runtime | NXNative |
| Game tested | Pokémon Shining Pearl |

## Local Validation

| Feature | Status |
|---|---|
| Native ARM64 execution | Functional |
| Application startup | Functional |
| Gameplay | Locally tested |
| Apple M4 compatibility | Locally tested |
| Full game completion | Not validated |
| Cross-device compatibility | Not validated |
| Quantitative benchmarks | Pending |

## Reproducibility

Users should consult the original NXNative documentation
for supported versions and authorized build requirements.

This repository focuses on host integration and
engineering documentation.

A complete clean-install reproduction test is pending.
The exact source revision used for the original local
build remains to be confirmed.

## Technologies

- Apple Silicon
- ARM64 / AArch64
- Metal
- C++
- Python
- Bash
- macOS application bundles
- Shader compilation
- Code signing
- GitHub Actions

## Legal Disclaimer

This repository does not distribute:

- Game ROMs, XCI or NSP files.
- Encryption keys.
- Nintendo firmware.
- Proprietary game assets.
- Proprietary executables.
- Complete playable applications.

Users must obtain their game files lawfully and comply
with applicable laws and licensing requirements.

This project is independent and unofficial.
It is not affiliated with or endorsed by Nintendo,
The Pokémon Company, Game Freak or ILCA.

All trademarks and intellectual property belong to
their respective owners.

## Credits

### Original Native Execution Technology

seedds — NXNative

https://github.com/seedds/nxnative

### macOS Integration and Documentation

Santiago — SantiaG090

Mechatronics Engineer.

AI-assisted engineering and documentation using ChatGPT.

## Related Projects

- [Apple Silicon Gaming Lab](https://github.com/SantiaG090/Apple-Silicon-Gaming-Lab)
- [Wonder macOS Build](https://github.com/SantiaG090/Wonder-macOS-Build)

---

*Exploring the limits of Apple Silicon, one project at a time.*
