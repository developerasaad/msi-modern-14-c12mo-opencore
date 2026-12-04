# Known issues

This list records observed symptoms and untested areas. It does not assign causes that have not been demonstrated.

## Observed

- Operating temperatures and power consumption are higher than expected.
- CPU temperature and frequency reporting is incomplete.
- The I2C touchpad can intermittently miss an initial tap or click even when pointer movement and dragging work.
- Internal audio microphone support is limited because the internal microphone is a DSP digital microphone. Headset microphone behavior is not established.
- The internal display and WhateverXe handoff have been difficult to validate on this Alder Lake-U panel. WhateverXe acceleration is treated as experimental for this specific laptop.

## Working peripherals

- The USB ports are working with the included `USBToolBox.kext` and `UTBMap.kext`. The mapping is specific to this laptop.
- The integrated Bison webcam is working. It is connected directly over USB, uses the working USB mapping and does not require a camera-specific kext.

## Partially working or untested

- Intel AX211 Wi-Fi uses an alpha AirportItlwm Sequoia build.
- Bluetooth, card reader, sleep/wake, display sleep/wake and long-term stability are not fully tested.
- The GPIO-interrupt touchpad path is configured. Polling is intentionally not used in the regular EFI, but interrupt behavior has not been comprehensively measured.
- HDMI and USB-C display output have not been comprehensively tested.
- The exact current WhateverXe 0.8.7 and Graphics 0.4.6 pairing has not been proven by the available records to have been boot-tested on the sanitized public EFI. Historical records prove earlier experiments with 0.8.0 and Graphics 0.4.1, not this exact current pairing.

## Not established

The project does not establish that CPU power management, GPU RC6, I2C controller power states or thermal behavior are caused by a particular ACPI table or kext. Those are separate investigations.
