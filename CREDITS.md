# Credits and third-party licensing

This configuration includes and references the projects below. Their components retain their respective licenses.

## Upstream projects included or referenced

- [Acidanthera OpenCorePkg](https://github.com/acidanthera/OpenCorePkg), including OpenCore 1.0.8 RELEASE and HfsPlus. OpenCore is distributed under its upstream BSD-3-Clause license.
- [Acidanthera Lilu](https://github.com/acidanthera/Lilu).
- [Acidanthera VirtualSMC](https://github.com/acidanthera/VirtualSMC).
- [Acidanthera VoodooPS2](https://github.com/acidanthera/VoodooPS2).
- [AlderLakeAudio](https://github.com/developerasaad/AlderLakeAudio) by Asaad Khan. The production EFI includes its v0.1.4 AppleALC and TGLDmic builds. AppleALC derives from [Acidanthera AppleALC](https://github.com/acidanthera/AppleALC); TGLDmic derives from [labrouss/TGLDmic](https://github.com/labrouss/TGLDmic) through [TGLDmic-Enhanced](https://github.com/rodrigosalesf/TGLDmic-Enhanced) and contains Intel Sound Open Firmware. The release license, notice and third-party license texts are in [LICENSES/AlderLakeAudio](LICENSES/AlderLakeAudio).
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

The ACPI tables and patches are specific to the target firmware. WhateverXe Graphics is downloaded separately and is not bundled here.

## Licensing

The repository's MIT license covers Asaad Khan's original configuration and documentation to the extent permitted by upstream licenses. Bundled third-party components retain their own terms. AlderLakeAudio's original material remains subject to its own license; its inclusion here does not grant additional rights to redistribute or modify that material. See the retained AlderLakeAudio license and notice for details. Consult the upstream projects for the licenses of the other components.
