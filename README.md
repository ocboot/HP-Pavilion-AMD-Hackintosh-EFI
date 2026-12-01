# HP Pavilion AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP Pavilion AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP Pavilion Aero 13 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Pavilion-AMD-Hackintosh-EFI/releases/download/latest/HP-Pavilion-Aero-13-Ryzen-EFI.7z) · [Details](https://ocboot.com/hp-pavilion-aero-13-efi/) |
| **HP Pavilion Laptop 15-cw1xxx Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Pavilion-AMD-Hackintosh-EFI/releases/download/latest/HP-Pavilion-Laptop-15-cw1xxx-Ryzen-EFI.7z) · [Details](https://ocboot.com/hp-laptop-15-cw1xxx-efi/) |

## Model Notes & BIOS Settings

### HP Pavilion Aero 13 Ryzen

Overall quite complete: 4K playback and decoding are smooth, 8K is mostly smooth, and CPU benchmarks are normal (only slightly lower than on Windows).

HP Pavilion Aero 13 (Ryzen Edition).

If equipped with a stock Micron SSD, it may be incompatible; swapping to another SSD is recommended.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-Pavilion-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
