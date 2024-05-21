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

Test the power conditions listed in the table below. \| indicates that the same condition as the previous line should be used. \|→ indicates the condition from the originating line *PLUS* the condition after the → should be used. Subsequent lines with \|→ use only the originating condition plus the condition on the line in question.

The nets to be used are mapped to their test points in the previous section.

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
| \|  | 3.3V       | +3.3V :x: |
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
| **I2C Testing** |
| Main Board (see below for procedure) |
| Sensor Board (see below for procedure) |

## I2C Tests

### Main Board
Connect an Arduino-compatible board to J5 using the Qwiic connector standard wiring (https://www.sparkfun.com/qwiic). Plug a ~1000 mAh LiPo battery into J6 taking care to connect the correct terminals.
Upload the following code.

*The BQ27441 will not work without a battery connected*

*Pullup resistors are not necessary for this test as the main board contains pullup resistors*

```c++
/******************************************************
* Test routine for I2C peripherals on BAIT v2.1
* 
* This code tests the I2C operation of the following peripherals:
* - BQ27441 Battery Fuel Gauge
* - SGTL5000 Audio Codec [x] NOT TESTED
* - RV-3028-C7 RTC
*
* A separate test is written for the peripherals on the sensor module:
* - TSL25911FN
* - BME680
*/

/************************** BATTERY FUEL GAUGE **************************/
// Battery Fuel Gauge Initialisation
#include <SparkFunBQ27441.h>

// Set BATTERY_CAPACITY to the design capacity of your battery.
const unsigned int BATTERY_CAPACITY = 1500;  // e.g. 850mAh battery

// Battery Fuel Gauge Setup
bool setupBQ27441(void) {
  // Use lipo.begin() to initialize the BQ27441-G1A and confirm that it's
  // connected and communicating.
  if (!lipo.begin())  // begin() will return true if communication is successful
  {
    // If communication fails, print an error message and loop forever.
    Serial.println("BQ27441: FAIL - Ensure battery is plugged in.");

    return false;
  }
  Serial.println("BQ27441: SUCCESS");

  // Uset lipo.setCapacity(BATTERY_CAPACITY) to set the design capacity
  // of your battery.
  lipo.setCapacity(BATTERY_CAPACITY);

  return true;
}

// Battery Fuel Gauge Helper Functions
void printBatteryStats() {
  // Read battery stats from the BQ27441-G1A
  unsigned int soc = lipo.soc();                    // Read state-of-charge (%)
  unsigned int volts = lipo.voltage();              // Read battery voltage (mV)
  int current = lipo.current(AVG);                  // Read average current (mA)
  unsigned int fullCapacity = lipo.capacity(FULL);  // Read full capacity (mAh)
  unsigned int capacity = lipo.capacity(REMAIN);    // Read remaining capacity (mAh)
  int power = lipo.power();                         // Read average power draw (mW)
  int health = lipo.soh();                          // Read state-of-health (%)

  // Now print out those values:
  String toPrint = "BQ27441: ";
  toPrint += String(soc) + "BQ27441: % | ";
  toPrint += String(volts) + " mV | ";
  toPrint += String(current) + " mA | ";
  toPrint += String(capacity) + " / ";
  toPrint += String(fullCapacity) + " mAh | ";
  toPrint += String(power) + " mW | ";
  toPrint += String(health) + "%";

  Serial.println(toPrint);
}

/************************** AUDIO CODEC **************************/
// Not included in testing

/************************** RTC **************************/
#include <RV-3028-C7.h>

RV3028 rtc;

bool setupRTC(){
  Wire.begin();
  delay(5);
  if (rtc.begin() == false) {
    Serial.println("RTC: FAIL");
    return false;
  }
  else{
    Serial.println("RTC: SUCCESS");
    return true;
  }
}

/************************** MAIN SETUP AND LOOP **************************/
void setup() {
  // Serial Connection
  while (!Serial) {
    Serial.begin(115200);
  }

  // Battery Fuel Gauge
  if (setupBQ27441()) {
    printBatteryStats();
  }
  
  // RTC
  setupRTC();

}

void loop() {
  // Nothing here
}

```

#### Expected Result
Attached computer should receive roughly the following messages over Serial connection from the microcontroller
```
[TIMESTAMP] -> BQ27441: SUCCESS
[TIMESTAMP] -> BQ27441: [SOME CONFIGURATION DATA]
[TIMESTAMP] -> RTC: SUCCESS
```

If either connection fails, the message will read "[SENSOR NAME]: FAIL".

### Sensors Board
Connect an Arduino-compatible board to J10 using the Qwiic connector standard wiring (https://www.sparkfun.com/qwiic) with pullup resistors (2.2 kOhm) on the SDA and SCL lines (`SDA --- 2.2k --- 3.3v` and `SCL --- 2.2k --- 3.3v`).
Upload the following code.

```c++
/************************************************************************
* Test routine for I2C sensors on BAIT v2.1
* 
* This code tests the I2C operation of the following sensors:
* - TSL25911FN
* - BME680
*
* A separate test is written for the peripherals on the main module:
* - BQ27441 Battery Fuel Gauge
* - SGTL5000 Audio Codec
* - RV-3028-C7 RTC
*/

/************************** LIGHT (TSL25911FN) **************************/
// Light Initialisation
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include "Adafruit_TSL2591.h"

Adafruit_TSL2591 tsl = Adafruit_TSL2591(2591);  // pass in a number for the sensor identifier (for your use later)

// TSL Setup
bool setupTSL(void) {
  if (tsl.begin()) {
    Serial.println("TSL2591: SUCCESS");
    return true;
  }

  Serial.println("TSL2591: FAIL");
  return false;
}

// TSL Functions
void printTSLDetails() {
  sensor_t sensor;
  tsl.getSensor(&sensor);
  String tslPrint = sensor.name;
  tslPrint += ", Driver Ver: ";
  tslPrint += sensor.version;
  tslPrint += ", Unique ID: ";
  tslPrint += sensor.sensor_id;
  tslPrint += ", Max Value: ";
  tslPrint += sensor.max_value;
  tslPrint += " lux, Min Value: ";
  tslPrint += sensor.min_value;
  tslPrint += " lux, Resolution: ";
  tslPrint += sensor.resolution;
  tslPrint += " lux";
  
  Serial.println(tslPrint);
  
  delay(500);
}

/************************** Environment (BME680) **************************/
#include "Adafruit_BME680.h"
Adafruit_BME680 bme;  // I2C

bool setupBME() {
  if (!bme.begin(0x76)) {
    Serial.println("BME680: FAIL");
    return false;
  } else {
    Serial.println("BME680: SUCCESS");
    return true;
  }
}

// BME Functions
void printBMEDetails() {
  while(!bme.performReading()){
    delay(1);
  }

  String bmePrint = "Temp: ";
  bmePrint += bme.temperature;
  bmePrint += " *C, pressure: ";
  bmePrint += bme.pressure/100.0;
  bmePrint += " hPa, humidity: ";
  bmePrint += bme.humidity;
  bmePrint += " %, gas resistance: ";
  bmePrint += bme.gas_resistance / 1000.0;
  bmePrint += " kOhms";
  
  Serial.println(bmePrint);
  
  delay(500);
}

/************************** MAIN SETUP AND LOOP **************************/
void setup() {
  // Serial Connection
  while (!Serial) {
    Serial.begin(115200);
  }

  // TSL Light Sensor
  if (setupTSL()) {
    printTSLDetails();
  }

  // BME680
  if(setupBME()){
    printBMEDetails();
  }
}

void loop() {
  // Nothing here
}

```

#### Expected Result
Attached computer should receive roughly the following messages over Serial connection from the microcontroller
```
[TIMESTAMP] -> TSL2591: SUCCESS
[TIMESTAMP] -> TSL2591, Driver Ver: 1, Unique ID: 2591, Max Value: 88000.00 lux, Min Value: 0.00 lux, Resolution: 0.00 lux
[TIMESTAMP] -> BME680: SUCCESS
[TIMESTAMP] -> Temp: ##.## *C, pressure: ####.## hPa, humidity: ##.## %, gas resistance: #.## kOhms
```

If either connection fails, the message will read "[SENSOR NAME]: FAIL".

# Test Results

## May 7
> From our testing, the voltage of  V_USB and VBUS is 4.36V when the USB-C power connected, J12 in USB ON position. Additionally, the V+, 3.3V, USB_VIN, 3V_QWIIC, 3V_QWIIC2, 3V_CODEC, 3V_SD all performed as 0V.
>>
>> The voltage on V_USB and V_BUS being 4.36V is very strange. V_USB should be the USB voltage (minus perhaps a small drop over F1). Can you check the voltage of the USB source (unplugged) and the power draw over USB (plugged in) under this condition?
>>
>> I think the V+ being at 0V (and thus the rest of the 3.3V lines being at 0V makes sense because Vin (Min) for the bq24074 is 4.35V (https://www.ti.com/product/BQ24074), so the V_BUS voltage is hitting the minimum operating condition of the charging IC.
>> 
>> So, the thing that is strange is the V_USB and V_BUS values (which should be the same as they are connected during J12 USB ON). Do you have any idea as to why they would be so low?

# Testing Upon Arrival

## No 3.3V, Low Power Chip Failure
### Description
The 3.3V line is not coming up on boot. It seems like the issue is that there are incorrect resistor values around the low power chip, causing it to start in shutdown mode.

The resistors are placed as follows (R? - EXPECTED - ACTUAL)
* R20 - 100k - 61.9k
* R22 - 1.02M - 61.9k
* R25 - 61.9k - 47.3k
* R26 - 115k - 115k

### Cause
The issue arises from the BOM document. Many resistors are listed (in the Device column) as SMD-RES-100K-1%-1/10W(0603), when in fact, they have other values and I think I didn't catch the error in creating the final BOM.

TODO: Double check this and all other resistor values.

*BUT THIS IS NOT WHAT IT SAYS IN THE BOM. CHECK THIS WITH SEEED. AND DOUBLE CHECK THE OTHER ONES...*























































