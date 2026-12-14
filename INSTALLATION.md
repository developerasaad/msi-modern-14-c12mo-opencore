# Installation

These instructions are for the MSI Modern 14 C12MO. Back up existing data and keep a working EFI backup before proceeding.

## Prerequisites

- A USB drive for the macOS installer and its EFI partition
- A second computer or existing macOS installation to create the installer and download the graphics package
- macOS Sequoia 15.8.x installer media; the tested system used 15.8.2, build 24H232
- A USB keyboard or mouse for recovery if the internal input devices do not attach

Secure Boot was disabled on the tested laptop. Other BIOS settings were not reliably recorded.

## SMBIOS

Generate unique `MacBookPro16,2` values with GenSMBIOS or `macserial`. Replace `SystemSerialNumber`, `MLB`, `SystemUUID` and `ROM` in both `EFI-Installer/EFI/OC/config.plist` and `EFI-Sequoia/EFI/OC/config.plist`. The public values are placeholders; do not publish your generated identifiers.

## Install macOS

1. Create a macOS Sequoia installer. For a Recovery-based installer, place `com.apple.recovery.boot` at the root of the EFI or FAT32 partition used by OpenCore.
2. Copy `EFI-Installer/EFI` to the installer drive's EFI System Partition, so it contains `EFI/BOOT/BOOTx64.efi` and `EFI/OC/config.plist`.
3. Boot the laptop from the USB drive's UEFI OpenCore entry and select the installer or Recovery. Press Space to show auxiliary entries if needed.
4. In Disk Utility, select the intended target partition. Preserve the Windows EFI, Windows and Linux volumes, and installer partition.
5. Install macOS, returning through the installer EFI for each reboot, and complete Setup Assistant.

## Configure the installed system

1. Copy `EFI-Sequoia/EFI` to the EFI partition used to boot the installed system after installation is complete. It contains WhateverXe 0.8.7, AMFIAnchor 0.1.2, AMFIAnchorInjector and the required Sequoia boot arguments.
2. Download [WhateverXe-Graphics-0.4.6.pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases/download/v0.4.6/WhateverXe-Graphics-0.4.6.pkg). Its SHA-256 is `70d5045937c3d34dabf6c5b7faf001bec904f6c64b6c1d4d0d350bea62200933`. Install it in the installed macOS system, not Recovery, and restart. Use the pinned package with the included kext.
3. Download the matching package from [AlderLakeAudio v0.1.4](https://github.com/developerasaad/AlderLakeAudio/releases/tag/v0.1.4) and follow its installation instructions. The production EFI already contains the required kexts.
4. Reset NVRAM from OpenCore after changing EFI configurations or SMBIOS values; press Space to expose the entry. Boot the installed Sequoia volume with the production EFI.
5. Check graphics with `system_profiler SPDisplaysDataType` and a Metal application. The current graphics pairing remains unverified on the public EFI.

## Recovery

If the production EFI fails to boot, start from the installer USB and select Recovery or the installed volume. Mount the installed EFI and restore the previous EFI or copy the installer EFI back. An OpenCore boot failure does not require erasing the macOS data volume.
