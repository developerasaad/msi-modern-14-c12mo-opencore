# Installation

This guide is specific to the MSI Modern 14 C12MO. The public EFI copies contain placeholder SMBIOS values and must not be used unchanged.

## Prerequisites

- MSI Modern 14 C12MO with a backup of the existing Windows and Linux data.
- A separate USB drive for the macOS installer and its EFI partition.
- A second computer or an existing macOS environment for creating the installer and downloading the graphics package.
- macOS Sequoia 15.8.x installer media. The project records used Sequoia 15.8.2, build 24H232.
- A USB keyboard or mouse for recovery if the internal input devices do not attach.

Do not erase or repartition a disk until its contents have been backed up and independently identified.

## BIOS settings

The project records verify that Secure Boot was disabled. Other BIOS settings were not reliably captured, so this repository does not prescribe unverified settings. Do not change unrelated firmware settings while troubleshooting.

## Generate unique SMBIOS data

Generate a unique SMBIOS set for this laptop with the current release of GenSMBIOS or `macserial`. Use the model `MacBookPro16,2`, then replace these values in **both** `EFI-Sequoia/EFI/OC/config.plist` and `EFI-Installer/EFI/OC/config.plist`:

- `SystemSerialNumber`
- `MLB`
- `SystemUUID`
- `ROM`

The public files contain `REPLACE_WITH_UNIQUE_SERIAL`, `REPLACE_WITH_UNIQUE_MLB`, an all-zero UUID and a zero ROM. Do not reuse serial data from another Hackintosh or publish the generated values.

## Prepare the installer

Create a standard macOS Sequoia installer using Apple's installer media and a method appropriate to your host. If using a Recovery-based installer, place the downloaded `com.apple.recovery.boot` directory at the root of the EFI or FAT32 partition used by OpenCore.

Copy the contents of `EFI-Installer/EFI` to the installer drive's EFI System Partition so that the partition contains:

```text
EFI/BOOT/BOOTx64.efi
EFI/OC/config.plist
```

Do not copy `EFI-Installer` itself to the partition.

## Install macOS

1. Boot the MSI from the USB drive's UEFI OpenCore entry.
2. Select the Sequoia installer or Recovery entry. Press Space to show auxiliary entries if necessary.
3. Use Disk Utility to select only the intended target partition. Do not erase the Windows EFI, Windows volume, Linux partitions or the installer partition.
4. Install macOS and allow every installer reboot to return through `EFI-Installer`.
5. Complete Setup Assistant. The installer configuration is intentionally conservative because the Recovery image does not contain the Intel graphics drivers required for acceleration.

## Configure the installed system

The current post-install EFI contains WhateverXe 0.8.7, AMFIAnchor 0.1.2, the AMFIAnchorInjector and the required Sequoia boot arguments. Copy `EFI-Sequoia/EFI` to the EFI partition used to boot the installed system, replacing the installer EFI only after the installation has completed.

Install the exact pinned package below from the official upstream release asset:

- Package: `WhateverXe-Graphics-0.4.6.pkg`
- Direct download: https://github.com/b00t0x/WhateverXe-Graphics/releases/download/v0.4.6/WhateverXe-Graphics-0.4.6.pkg
- SHA-256: `70d5045937c3d34dabf6c5b7faf001bec904f6c64b6c1d4d0d350bea62200933`

Open the package inside the installed macOS system, let it finish, and restart. Do not install the package in Recovery. Do not use a generic latest-release URL, and do not independently mix a different WhateverXe.kext with this package without testing the pair.

## Reboot and verify

1. Reset NVRAM once from OpenCore after changing EFI configurations or SMBIOS values. Press Space to expose the Reset NVRAM entry.
2. Boot the installed Sequoia volume with `EFI-Sequoia`.
3. Confirm that WhateverXe and the graphics payload load before judging acceleration. A practical check is `system_profiler SPDisplaysDataType` and an application that uses Metal. Save the output with the macOS version and EFI checksum.
4. If the display is black or the system does not reach the login screen, return to the installer EFI or restore the previous EFI backup. Use an external display or USB input for diagnosis if available.

## Recovery

Keep a known-good copy of the previous EFI outside the target partition. If `EFI-Sequoia` fails:

1. Boot the installer USB.
2. Select Recovery or the installed volume with `EFI-Installer`.
3. Mount the installed EFI and restore the previous EFI or copy the installer EFI back.
4. Do not erase the macOS data volume merely because OpenCore fails to boot.

The public EFI was structurally validated with OpenCore 1.0.8 `ocvalidate`; that does not guarantee hardware boot success after SMBIOS replacement.
