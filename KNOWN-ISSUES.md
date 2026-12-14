# Known issues

- Operating temperatures and power consumption are higher than expected. CPU temperature and frequency reporting is incomplete.
- The I2C touchpad can miss an initial tap or click. GPIO interrupt mode is configured; its behavior has not been comprehensively measured.
- Intel Iris Xe acceleration and internal display handoff remain experimental. The current WhateverXe 0.8.7 and Graphics 0.4.6 pairing has not been boot-tested on the public EFI.
- Intel AX211 Wi-Fi uses an alpha AirportItlwm Sequoia build.
- Bluetooth is not working; support is under development.
- The card reader, sleep and wake, display sleep and wake, HDMI and USB-C display output, and long-term stability have not been comprehensively tested.

For audio limitations and troubleshooting, see [AlderLakeAudio](https://github.com/developerasaad/AlderLakeAudio).
