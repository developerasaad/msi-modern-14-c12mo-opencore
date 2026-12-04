# Credits and third-party licensing

This repository contains an OpenCore configuration assembled for the MSI Modern 14 C12MO. It does not claim authorship of any third-party project, binary, ACPI compiler output or graphics payload.

## Upstream projects included or referenced

- [Acidanthera OpenCorePkg](https://github.com/acidanthera/OpenCorePkg), including OpenCore 1.0.8 RELEASE and HfsPlus. OpenCore is distributed under its upstream BSD-3-Clause license.
- [Acidanthera Lilu](https://github.com/acidanthera/Lilu).
- [Acidanthera VirtualSMC](https://github.com/acidanthera/VirtualSMC).
- [Acidanthera VoodooPS2](https://github.com/acidanthera/VoodooPS2).
- [Acidanthera AppleALC](https://github.com/acidanthera/AppleALC).
- [Acidanthera NVMeFix](https://github.com/acidanthera/NVMeFix).
- [Acidanthera BrightnessKeys](https://github.com/acidanthera/BrightnessKeys).
- [Acidanthera RestrictEvents](https://github.com/acidanthera/RestrictEvents).
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C), including VoodooInput and VoodooGPIO.
- [USBToolBox](https://github.com/USBToolBox/kext).
- [OpenIntelWireless itlwm](https://github.com/OpenIntelWireless/itlwm), including the AirportItlwm Sequoia build.
- [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware).
- [WhateverXe](https://github.com/b00t0x/WhateverXe) by b00t0x and contributors.
- [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics) by b00t0x and contributors. The graphics package is not bundled; the installation guide links to the official asset.
- [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) and its WhateverXe signing anchor injector.
- [OpenCore Simplify](https://github.com/lzhoang2801/OpCore-Simplify), which informed parts of the original configuration workflow but is not required to use this repository.

The ACPI tables and patches are hardware-specific material from the target firmware and are included as part of the configuration baseline. Review upstream notices and licenses before redistributing modified binaries or source-derived material.

## Licensing status

The MIT license in this repository applies only to Asaad Khan's original documentation and configuration work, to the extent permitted by the upstream licenses. It does not override third-party licenses. The bundled EFI contains third-party binaries whose licenses remain those of their upstream projects.

The repository intentionally does not bundle the WhateverXe Graphics `.pkg`, proprietary Apple graphics binaries or other Apple payloads. Download those only from the official upstream links documented in `INSTALLATION.md`.

Before publication, maintainers should retain the upstream license and notice files required by each binary distribution. This working release includes attribution and upstream links, but a complete component-by-component license-text audit remains a release review item.
