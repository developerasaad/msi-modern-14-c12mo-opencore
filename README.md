# MSI Modern 14 C12MO OpenCore

An OpenCore configuration for the **MSI Modern 14 C12MO** running macOS Sequoia. This project was developed and tested on the author's MSI Modern 14 C12MO and remains under active development, with ongoing work on hardware compatibility, stability and power management. Compatibility with other hardware configurations has not been verified.

## Development status

This repository is a public baseline of the existing local EFI configurations. Structural validation is documented, but the sanitized public copies have not themselves been booted after the identifier replacement. Replace the SMBIOS placeholders before use.

## Tested hardware

| Component | Detected hardware | Status |
|---|---|---|
| Laptop | MSI Modern 14 C12MO, MS-14J1, revision 1.0 | Working baseline |
| BIOS | E14J1IMS.30E, 2024-02-05 | Working baseline |
| CPU | Intel Core i5-1235U, Alder Lake-U15, 2 performance cores + 8 efficiency cores, 12 threads | Working baseline |
| Graphics | Intel Iris Xe, PCI ID 8086:46A8 | Partially working; WhateverXe acceleration is experimental on this panel |
| Internal display | 1920×1080 eDP panel | Partially working; display handoff and acceleration require testing on the target |
| Memory | 8 GB, according to project records | Working baseline |
| Storage | Micron 2400 512 GB NVMe | Working baseline |
| Wi-Fi | Intel AX211 CNVi | Partially working; AirportItlwm is an alpha Sequoia build |
| Bluetooth | Intel AX211 Bluetooth | Not tested in the public baseline |
| Touchpad | ELAN 04F3:3282 I2C touchpad | Partially working; GPIO interrupt mode is configured, initial taps can be missed |
| Keyboard | Internal PS/2 keyboard | Working baseline |
| Audio | Realtek ALC256 codec, subsystem 1462:13FE | Partially working; internal digital microphone is not supported by this configuration |
| Card reader | Realtek RTS5129 | Not tested |
| USB | Intel xHCI controller and USB ports | Working with the included USBToolBox.kext and UTBMap.kext; the device ports are mapped for this laptop |
| Camera | Bison webcam, connected directly over USB | Working; no camera-specific kext is required. It uses the working USB mapping |

## Software baseline

- Target OS: macOS Sequoia 15.8.2, build 24H232, verified in the project records.
- OpenCore: 1.0.8 RELEASE.
- SMBIOS model: MacBookPro16,2. The serial number, MLB, UUID and ROM are placeholders in this public copy.
- Graphics: WhateverXe.kext 0.8.7 is present in `EFI-Sequoia`.
- Graphics package: the current matching asset is WhateverXe Graphics 0.4.6. Its direct URL, checksum and verification status are documented in `INSTALLATION.md`.

The records contain earlier physical and virtual experiments with WhateverXe 0.8.0 and Graphics 0.4.1. The current 0.8.7/0.4.6 pairing was staged locally, but the available records do not prove that this exact sanitized public pairing was boot-tested on hardware. Treat that as an open release blocker rather than assuming compatibility.

## EFI configurations

- **`EFI-Installer/EFI`** is for the macOS installer, Recovery, and installer reboots. It uses a minimal installer-oriented configuration and disables acceleration through the Recovery path.
- **`EFI-Sequoia/EFI`** is for regular macOS Sequoia operation after installation. It contains WhateverXe, AMFIAnchor and the full post-install device set used by the current baseline.

Copy the `EFI` directory inside the selected configuration to the target EFI System Partition. Do not copy the enclosing repository directory.

## Documentation

- [Installation](INSTALLATION.md)
- [Known issues](KNOWN-ISSUES.md)
- [Credits and third-party licensing](CREDITS.md)

## License

The MIT license in this repository applies only to the author's original configuration and documentation to the extent that the author holds the necessary rights. It does not relicense third-party binaries, ACPI tables or source material. See [CREDITS.md](CREDITS.md).

## Maintainer

Asaad Khan — [@developerasaad](https://github.com/developerasaad)
