# RTC Battery
* Add test pads for:
  - [ ] RTC Battery Voltage
  - [ ] RTC_3V Voltage
* Test Battery Voltage
* Test RTC_3V Voltage

# Test Suite

| Condition(s)   | Net(s) | Expected Result |
| ----------- | ----------- | ----|
| **Short Testing** |
| | VBUS - GND | no short |
| **Power Rail Testing** |
| *USB Power* |
| USB-C power connected; J12 in USB OFF position | VBUS      | 0V |
| \| | V_USB     | +5V |
| USB-C power connected; J12 in USB ON position  | VBUS      | +5V |
| \|  | V_USB      | +5V |
| \|  | V+         | +4.4V |
| \|  | 3.3V       | +3.3V |
| \|  | USB_VIN    | +3.3V |
| \|  | 3V_QWIIC   | +3.3V |
|  \| | 3V_QWIIC2  | +3.3V |
|  \| | 3V_CODEC   | +3.3V |
|  \| | 3V_SD      | +3.3V |
| \| → QWIIC_EN - GND   | 3V_QWIIC      | 0V |
| \|→ QWIIC2_EN - GND  | 3V_QWIIC2     | 0V |
| \|→ CODEC_EN - GND   | 3V_CODEC     | 0V |
| \|→ SD_EN - GND      | 3V_SD     | 0V |
| *Solar Power* |
| +6V connected to J8, pin 2; J12 in USB OFF position | VBUS      | +6V |
| \| | V_USB     | 0V |
| +6V connected to J8, pin 2; J12 in USB ON position  | VBUS      | +6V |
| \|  | V_USB      | 0V |
| \|  | V+         | +4.4V |
| \|  | 3.3V       | +3.3V |
| \|  | USB_VIN    | +3.3V |
| \|  | 3V_QWIIC   | +3.3V |
| \|  | 3V_QWIIC2  | +3.3V |
| \|  | 3V_CODEC   | +3.3V |
| \|  | 3V_SD      | +3.3V |
| \|→ QWIIC_EN - GND   | 3V_QWIIC      | 0V |
| \|→ QWIIC2_EN - GND  | 3V_QWIIC2     | 0V |
| \|→ CODEC_EN - GND   | 3V_CODEC     | 0V |
| \|→ SD_EN - GND      | 3V_SD     | 0V |
| *Battery Power* |
| LiPo battery (single cell, 3.7-4.2V) connected to J6; J12 in BATTERY OFF position | VBUS      | 0V |
| \| | V_USB     | 0V |
| \| | V_BATT     | 0V |
| LiPo battery (single cell, 3.7-4.2V) connected to J6; J12 in BATTERY ON position  | VBUS      | 0V |
| \|  | V_USB      | 0V |
| \|  | V_BATT     | 3.7-4.2V |
| \|  | V+         | 3.7-4.2V |
| \|  | 3.3V       | +3.3V |
| \|  | USB_VIN    | +3.3V |
| \|  | 3V_QWIIC   | +3.3V |
| \|  | 3V_QWIIC2  | +3.3V |
| \|  | 3V_CODEC   | +3.3V |
| \|  | 3V_SD      | +3.3V |
| \|→ QWIIC_EN - GND   | 3V_QWIIC      | 0V |
| \|→ QWIIC2_EN - GND  | 3V_QWIIC2     | 0V |
| \|→ CODEC_EN - GND   | 3V_CODEC     | 0V |
| \|→ SD_EN - GND      | 3V_SD     | 0V |
| **Functional Testing** |
| USB-C power connected; J12 in USB ON position  | 3.3V      | +3.3V |
| \|  | 3V_EN         | +3.3V |
| \|  | V+         | +5V |
| *then* short 3.3V to !SLEEP for >4 ms and then remove short | 3.3V | 0V |
| \|  | 3V_EN         | 0V |
| \|  | V+         | +5V |
| *after ~295s (4m,55s)* | 3.3V | +3.3V |
| \|  | 3V_EN         | +3.3V |
| \|  | V+         | +5V |

# Test Points
* GND
* VBUS
* V_USB
* 3.3V
* 3V_QWIIC
* 3V_QWIIC2
* 3V_CODEC
* 3V_SD
* QWIIC_EN
* QWIIC2_EN
* CODEC_EN
* SD_EN
* !SLEEP
* 3V_EN


