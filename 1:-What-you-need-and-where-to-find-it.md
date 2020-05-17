## Components needed
### The Current Hardware Necessary to assemble an ESParaSite (v0.4)

_While Amazon has a pretty decent selection of these parts in the US  and can get most of them to you quickly if you have Prime, many if not most will cost 2x-5x what you can get them off of AliExpress or Ebay for.  I purchased off of Amazon for speed but would suggest an alternate, if you can afford to wait 2-4 weeks for your parts to arrive. -DMM_

_**NOTE: Please be careful as some components can have multiple names, please follow the pictures in the github for reference.**_

***
Shopping List:
* 1 - NodeMCU/Mini NodeMcu Lua 4M Bytes WLAN WIFI Internet Development Board Base on ESP8266 ESP-12F
* 1 - DHT12 Digital Temperature & Humidity Sensor 
* 1 - MLX90614ESF Non-contact Infrared Temperature Sensor Module
* 1 - DS3231 RTC Real-Time Clock w/ AT24C32 I2C EEPROM Memory Module
* 1 - LR2032/LIR2032/LI2032/ML2032 Li-Ion Rechargeable Button Cell  Battery 
* 1 - SI1145 Digital UV Index/IR/Visible Light Sensor
* 1 - BME280 Temperature Humidity Barometric Pressure Sensor Module
* 2 - 10kOhm Resistors
* 2m - 22/4 Stranded Shielded Cable
* heat shrink tubing

Alternative ESP8266 Boards - 
_In future ESParaSite versions, some features may be restricted based on the Flash available onboard the Module_
* ESP-01S ESP8266 Serial Wireless WiFi Transceiver Receiver Module 512kB SPI Flash (Blue Board) [will have reduced functionality due to limited flash]
* ESP-01S ESP8266 Serial Wireless WiFi Transceiver Receiver Module 1MB SPI Flash (Black Board) [will have reduced functionality due to limited flash]
* ESP12E/F ESP8266 ESP-12E ESP12E WiFi Wireless Transceiver Wireless WiFi Module Development Board LWIP AP+STA for Arduino
* you can use this board to adapt a surface mount ESP12E/F to an ESP01-S socket <https://www.tindie.com/products/gumslone/esp-07-or-esp-12-to-a-super-esp-01-converter-board/>
* NodeMCU/Mini NodeMcu Lua 4M Bytes WLAN WIFI Internet Development Board Base on ESP8266 ESP-12F
* WeMos D1 Mini NodeMCU Lua ESP-12 WeMos D1 Mini WIFI 4M Bytes Development Board Module ESP8266

---
### ESP-01S
**ESP-01S ESP8266 Serial Wireless WiFi Transceiver Receiver Module 1MB SPI Flash DC3.0-3.6V**

Amazon US Search
https://www.amazon.com/s?k=esp-01s&ref=nb_sb_noss_1

AliExpress Search
https://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20190401100652&SearchText=ESP-01s

Sparkfun
https://www.sparkfun.com/products/13678

What DocMadmag Bought
https://www.amazon.com/Makerfocus-ESP8266-Wireless-Transceiver-Compatible/dp/B01EA3UJJ4/ref=sr_1_3?keywords=esp-01s&qid=1554141809&s=gateway&sr=8-3

---
### MLX90614ESF GY-906
**GY-906 MLX90614ESF Non-contact Infrared Temperature Sensor Module IIC I2C Serial**

Amazon US Search
https://www.amazon.com/s?k=Gy-906&ref=nb_sb_noss_2

AliExpress Search
https://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20190401101419&SearchText=GY-906

What DocMadmag Bought
https://www.amazon.com/gp/product/B071VF2RWM/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1

---
### DHT12
**DHT12 Digital Temperature & Humidity Single Bus I2C**  
_**NOTE: MANY AM2320 sensors (Black case)are included in DHT12 results.  This sensor is **NOT SUPPORTED!!!** Make sure you get the DHT12 (light blue case)._

Amazon US Search
https://www.amazon.com/s?k=DHT12&ref=nb_sb_noss_2

AliExpress Search
https://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20190401101916&SearchText=DHT12

What DocMadmag Bought
https://www.ebay.com/itm/112552937850

---
### DS3231 RTC Real-Time Clock
**DS3231 RTC Real-Time Clock w/ AT24C32 I2C EEPROM Memory Module**  
_**NOTE: It is important that you choose a Module with an AT24C32 EEPROM chip as it is used to store the Lifetime Counters._

Amazon US Search
https://www.amazon.com/s?k=DS3231&i=electronics&ref=nb_sb_noss_2

Aliexpress link
https://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20190401102331&SearchText=DS3231

What DocMadmag Bought
https://www.amazon.com/gp/product/B07HWXZZFP/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1

---
### LI2032 Rechargeable Battery
**2032 Battery Li-Ion Rechargeable Button Cell LR2032/LIR2032/LI2032/ML2032 (NOT CR2032!!!!!)**  
_**Note: You may want to source this from a local battery supplier, due to shipping regulations._  ****

Amazon US Search
https://www.amazon.com/s?k=LI2032&ref=sr_gnr_aps

What DocMadmag Bought
https://www.amazon.com/gp/product/B07JNJH3WV/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1

---
### SI1145
**SI1145 Digital UV Index/IR/Visible Light Sensor**

Amazon US Search
https://www.amazon.com/s?k=si1145&ref=nb_sb_noss_2

AliExpress 
https://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20190401103342&SearchText=si1145

Adafruit
https://www.adafruit.com/?q=si1145

What DocMadmag Bought
https://www.amazon.com/Adafruit-Flora-UV-Index-Sensor/dp/B00SK8NX76/ref=sr_1_6?keywords=si1145&qid=1554143594&s=gateway&sr=8-6

---
### BME280
**Temperature Humidity Barometric Pressure Sensor Module with IIC I2C**  
_**NOTE: Be VERY VERY careful as this sensor is easily confused by vendors with the BMP280 (note the "P") which has less functions._

Amazon US Search
https://www.amazon.com/s?k=BME280&ref=nb_sb_noss_2

AliExpress
https://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20190407100947&SearchText=BME280

What DocMadmag Bought
https://www.amazon.com/gp/product/B07KR24P6P/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1

***
### Cable  
**22/4 Stranded Shielded Cable**
* Most often called "Security Cable", "Control Cable" or "Headphone Cable"
* Wire Gauge isn't important, but keep it between 22AWG and 28AWG for ease of use.
* Shielded is highly recommended, but not required.


