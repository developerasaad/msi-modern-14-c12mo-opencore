# MSI Modern 14 C12MO OpenCore

OpenCore configuration for the MSI Modern 14 C12MO running macOS Sequoia. The project was developed and tested on the physical laptop; the public EFI with placeholder identifiers and the current graphics and audio binaries has not been boot-tested. Replace the SMBIOS placeholders before use.

## Hardware

| Component | Hardware | Status |
|---|---|---|
| Laptop | MSI Modern 14 C12MO, MS-14J1, revision 1.0 | Working baseline |
| BIOS | E14J1IMS.30E, 2024-02-05 | Working baseline |
| CPU | Intel Core i5-1235U, Alder Lake-U15, 2 performance cores, 8 efficiency cores, 12 threads | Working baseline |
| Graphics | Intel Iris Xe, PCI ID 8086:46A8 | Experimental acceleration |
| Display | 1920×1080 eDP | Display handoff and acceleration need testing |
| Memory | 8 GB | Working baseline |
| Storage | Micron 2400 512 GB NVMe | Working baseline |
| Wi-Fi | Intel AX211 CNVi | Partially working; alpha AirportItlwm Sequoia build |
| Bluetooth | Intel AX211 | Not working; under development |
| Touchpad | ELAN 04F3:3282 I2C | Initial taps can be missed |
| Keyboard | Internal PS/2 | Working baseline |
| Audio | Realtek ALC256, subsystem 1462:13FE | AlderLakeAudio; current EFI integration not hardware-tested |
| Card reader | Realtek RTS5129 | Not tested |
| USB | Intel xHCI | Working with the included USBToolBox and laptop-specific UTBMap |
| Camera | Bison USB webcam | Working with the included USB mapping |

## Software

- macOS Sequoia 15.8.2, build 24H232
- OpenCore 1.0.8 RELEASE
- MacBookPro16,2 SMBIOS; serial number, MLB, UUID and ROM are placeholders
- WhateverXe 0.8.7 with WhateverXe Graphics 0.4.6; this exact pairing has not been boot-tested on the public EFI

## EFI configurations

- `EFI-Installer/EFI` is for the macOS installer, Recovery and installer reboots. Acceleration is disabled for Recovery.
- `EFI-Sequoia/EFI` is for the installed system and includes WhateverXe, AMFIAnchor and the production device kexts.

Copy the `EFI` directory inside the chosen configuration to the EFI System Partition.

## Audio

[AlderLakeAudio](https://github.com/developerasaad/AlderLakeAudio) provides support for the internal speakers, digital microphone, 3.5 mm jack and automatic audio switching. Its kexts are included in the production EFI. Install the matching package from [AlderLakeAudio v0.1.4](https://github.com/developerasaad/AlderLakeAudio/releases/tag/v0.1.4) to complete setup.

## Documentation

- [Installation](INSTALLATION.md)
- [Known issues](KNOWN-ISSUES.md)
- [Credits and licensing](CREDITS.md)

## License

The repository's [MIT license](LICENSE) applies to the author's original configuration and documentation. Third-party components retain their own licenses; see [CREDITS.md](CREDITS.md).

Maintained by Asaad Khan ([developerasaad](https://github.com/developerasaad)).
