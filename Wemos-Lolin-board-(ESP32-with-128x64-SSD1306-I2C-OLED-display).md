This board is available on [AliExpress](https://www.aliexpress.com/item/Lolin-ESP32-OLED-wemos-for-Arduino-ESP32-OLED-WiFi-Modules-Bluetooth-Dual-ESP-32-ESP-32S/32807531243.html?spm=2114.search0104.3.10.IYFXEZ&ws_ab_test=searchweb0_0,searchweb201602_1_10152_10065_10151_10344_10068_10345_10342_10343_10340_10341_10541_10562_10084_10083_10304_10307_10302_5080011_10539_10312_10059_10313_10314_10184_10534_10533_100031_10604_10603_10103_10594_10557_10596_10595_10142_10107,searchweb201603_12,ppcSwitch_5&algo_expid=d935a260-bd60-4a89-9393-4ae6fbae7728-1&algo_pvid=d935a260-bd60-4a89-9393-4ae6fbae7728&rmStoreLevelAB=5) and it is basically a clone of the [D-duino-32](https://www.tindie.com/products/lspoplove/d-duino-32-v2arduino-and-node32-and-esp32-and-096oled/), featuring the official Espressif Systems [ESP-WROOM-32](http://espressif.com/en/esp-wroom-32/resources) module.

First, make sure to have installed the driver for the Silicon Labs CP210x USB to UART Bridge Virtual COM Port (VCP). The driver files for your OS are available at this link:
https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

To install ESP32 core on Arduino follow the instructions on this page:
https://github.com/espressif/arduino-esp32#installation-instructions

Download the display library in .zip for easier import on Arduino IDE: https://github.com/squix78/esp8266-oled-ssd1306

Download zip here: https://github.com/squix78/esp8266-oled-ssd1306/archive/master.zip and
and use Sketch-> Include Library -> Add .ZIP Library

Use the settings from the product page on aliexpress: https://www.aliexpress.com/item/Lolin-ESP32-OLED-wemos-for-Arduino-ESP32-OLED-WiFi-Modules-Bluetooth-Dual-ESP-32-ESP-32S/32807531243.html

* board name WEMOS LOLIN32
* flash frequency 80Mhz (or 40Mhz to go slower)
* upload speed 921600 baud
* port (whichever your system chooses)

From the library examples load:
File -> Examples -> ESP8266 and ESP32 Oled Driver for SSD1306 display -> SSD1306DrawingDemo

This ESP32 board requires the SSD1306 libraries to communicate with the OLED display, so make sure to include:
`#include "SSD1306.h" // alias for #include "SSD1306Wire.h"`

On this board the I2C communication pins to the OLED display are pin5 (SDA) and pin4 (SCL), so make sure to change the pins in the initialization:
`SSD1306  display(0x3c, 5, 4);`

Load program.

Success!

![Pinout with SDA/SCL](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/07/lolin32-oled-pinout.jpg?resize=1024%2C590&ssl=1)
