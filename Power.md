# Configuration

| Teensy | OLED | mA  | mW  |
| ------ | ---- | --- | --- |
| F0     | y    | 134 | 546 |

F0
: Full Power, minimal processing

# Power Testing
## SD Card

The SD Card power consumption was tested by turning the SD Card regulator on and off and measuring the difference in current and power using the built-in fuel gauge.

In SDIO mode using the SDFat library, the SD Card was initialise using `sd.begin(SdioConfig(FIFO_SDIO))` and the power was measured for 20 seconds. Then the power was measured for 20 seconds with the power to the SD Card's 3.3v regulator turned off.

| Mode | Current (mA) | Power (mW) |
| ---- | ------------ | ---------- |
| Dis  | -126         | -505       |
| En   | -146         | -585       |
| Dis  | -126         | -505       |
| En   | -146         | -584       |
| Dis  | -126         | -505       |
| En   | -146         | -584       |

It seems like there's a 20 mA (80 mW) difference in draw with the SD card enabled over a measured span of 20 s. So it might be worth keeping the independent regulator.