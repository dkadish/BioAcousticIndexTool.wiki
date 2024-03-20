# RTC Battery
* Add test pads for:
  - [ ] RTC Battery Voltage
  - [ ] RTC_3V Voltage
* Test Battery Voltage
* Test RTC_3V Voltage

# Test Points Listing
1. *N/A* (3.3V_SW)
1. *N/A*
1. *N/A* (GND2)
1. GND
1. VBUS
1. V_USB
1. 3.3V
1. 3V_QWIIC
1. 3V_QWIIC2
1. 3V_CODEC
1. 3V_SD
1. QWIIC_EN
1. QWIIC2_EN
1. CODEC_EN
1. SD_EN
1. !SLEEP
1. *N/A*
1. 3V_EN
1. *N/A*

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
| \|→ QWIIC_EN - GND   | 3V_QWIIC      | 0V |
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

## I2C Tests

### Main Board
Connect an Arduino-compatible board to J??. 
Upload the `` sketch.

*Pullup resistors are not necessary for this test as the main board contains pullup resistors*

#### Expected Result

### Sensors Board
Connect an Arduino-compatible board to J?? with pullup resistors (2.2 kOhm) on the SDA and SCL lines (`SDA --- 2.2k --- 3.3v` and `SCL --- 2.2k --- 3.3v`).
Upload the `` sketch.

#### Expected Result
Attached computer should receive roughly the following messages over Serial connection from the microcontroller
```
[TIMESTAMP] -> TSL2591: SUCCESS
[TIMESTAMP] -> TSL2591, Driver Ver: 1, Unique ID: 2591, Max Value: 88000.00 lux, Min Value: 0.00 lux, Resolution: 0.00 lux
[TIMESTAMP] -> BME680: SUCCESS
[TIMESTAMP] -> Temp: ##.## *C, pressure: ####.## hPa, humidity: ##.## %, gas resistance: #.## kOhms
```

If either connection fails, the message will read "[SENSOR NAME]: FAIL".