# ThinkPad W — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ThinkPad W** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ThinkPad W530** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-W-Hackintosh-EFI/releases/download/latest/ThinkPad-W530-EFI.7z) · [Details](https://ocboot.com/thinkpad-w530-efi/) |
| **ThinkPad W541** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-W-Hackintosh-EFI/releases/download/latest/ThinkPad-W541-EFI.7z) · [Details](https://ocboot.com/thinkpad-w541-efi/) |

## Model Notes & BIOS Settings

### ThinkPad W530

ThinkPad W530 (i7-3720QM + Quadro K1000M, 3rd Gen Ivy Bridge mobile workstation) Hackintosh, currently running Catalina 10.15.7. High Sierra 10.13.6 and Mojave 10.14.6 are also supported.

### ThinkPad W541

ThinkPad W541 (i7-4810MQ + Quadro K2100M, mobile workstation) Hackintosh running Big Sur 11.7.3. HD 4600 iGPU has full acceleration.

Notes:
- High-resolution display (~2880, just under 3K); Quadro K2100M dGPU is unsupported in macOS and runs on iGPU instead. Installation is relatively complex.
1. Maximum supported version is Big Sur.
2. During installation, use `config-install.plist` (rename it to `config.plist` after backing up the original `config.plist`). You can try booting the installer with the default `config.plist` first; if it fails, switch to `config-install.plist`.
3. After entering macOS, restore the original `config.plist`.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ThinkPad-W-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
