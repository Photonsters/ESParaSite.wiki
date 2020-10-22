# ESParaSite API
_Note: The initial version of the ESParaSite API corresponds to Version 1.1 of ESParaSite.  It is expected that some things will change and the changes will be noted inline along with the versions that the change occurs in._

ESParaSite has an API that is accessible by pointing an HTTP client to:

_http://\<esparasite mDNS name\>.local/api?\<argument\>_

Only single arguments at a time are currently supported.

With 2 noted exceptions, the return values are parseable JSON.
<hr>
The following arguments are supported:<br>

### readAmbient

_readAmbient_ returns a JSON string representing the Ambient Sensor data as below:<br>
```json
{
    "class": "ambient",
    "timestamp": 443,
    "ambTempC": 25.24,
    "ambHumid": 56.58,
    "ambPres": 1005.35,
    "ambAlt": 63.89922
}
```
**timestamp** - The 'timestamp' value is a Unix epoch64 value for the UTC time of the request. <br>
**ambTempC** - The current ambient temperature in Celsius. <br>
**ambHumid** - The relative Humidity as a percentage. <br>
**ambPres** - The barometric pressure in millibars (hectopascals). <br>
**ambAlt** - (Currently uncalibrated) altimeter value in metres above sea level. <br>

### readChamber

_readChamber_ returns a JSON string representing the Print Chamber Sensor data as below:
```json
{
    "class": "chamber",
    "timestamp": 467,
    "cmbTempC": 24.5,
    "cmbHumid": 47.3,
    "cmbDewPt": 12.56711
}
```
**timestamp** - The 'timestamp' value is a Unix epoch64 value for the UTC time of the request. <br>
**cmbTempC** - The current chamber temperature in Celsius. <br>
**cmbHumid** - The relative Humidity as a percentage. (this sensor value is highly inaccurate and probably should not be used.) <br>
**cmbDewPt** - The Print Chamber Dewpoint calculated from the Chamber Temperature and Chamber Humidity. 

### readCurrent

_readCurrent_ returns a JSON string representing a point-in-time data feed, provided for graphing and capturing data coming from the ESParaSite. 

the format is below:

```json
{"ts":1592362698,"at":24.4,"ah":54.88,"ct":23.7,"ch":45,"lt":24.23,"st":23.51,"lo":0}
```
**ts** - A Unix epoch64 value for the UTC time of the request. <br>
**at** - The current ambient temperature in Celsius. <br>
**ah** - The relative ambient Humidity as a percentage. <br>
**ct** - The current chamber temperature in Celsius. <br>
**ch** - The relative chamber Humidity as a percentage. <br>
**lt** - The current LED temperature in Celsius. <br>
**st** - The current Screen temperature in Celsius. <br>
**lo** - The current on/off status of the LED Array. <br>

### readEeprom

_readEeprom_ returns a JSON string representing the data stored on the EEPROM chip on the RTC board as below:

```json
{
    "class": "eeprom",
    "timestamp": 548,
    "lastWrtTS": 544,
    "firstOnTS": 0,
    "eprmLedLS": 47730,
    "eprmScrLS": 47730,
    "eprmFepLS": 47730,
    "lastSegAddr": 64
}
```
**timestamp** - The 'timestamp' value is a Unix epoch64 value for the UTC time of the request. <br>
**lastWrtTS** - The Unix epoch64 value for the UTC timestamp of the last EEPROM Write. <br>
**firstOnTS** - The Unix epoch64 value for the UTC timestamp of the first boot of ESParaSite. <br>
**eprmLedLS**  - The lifetime counter for the LED Array (time in seconds the LED has been printing) <br>
**eprmScrLS** - The lifetime counter for the LCD Screen (time in seconds the Screen has been printed with) <br>
**eprmVatLS** - The lifetime counter for the film in the vat (time in seconds the film has been printed with) <br>
**lastSegAddr** - The last EEPROM segment written (See [ESParaSite--EEPROM-Format](https://github.com/Photonsters/ESParaSite/wiki/ESParaSite--EEPROM-Format))

### readEnclosure

_readEnclosure_ returns a JSON string representing current data about the printer but not stored in EEPROM as below:

```json
{
    "class": "enclosure",
    "timestamp": 570,
    "caseTempC": 25.25,
    "printerLS": 570,
    "curScrLS": 47730,
    "curLedLS": 47730,
    "curVatLS": 47730
}
```
**timestamp** - The 'timestamp' value is a Unix epoch64 value for the UTC time of the request. <br>
**caseTempC** - The current temperature inside the printer case - Provided by the temperature sensor on the RTC Module.<br>
**printerLS** - The number of seconds since the first boot of ESParaSite. Calculated from the 'firstOnTS' value in 'readEeprom'.<br>
**curLedLS**  - The lifetime counter for the LED Array (time in seconds the LED has been printing) _This is the RAM value, not the EEPROM value and can be up to 30 seconds ahead of the EEPROM Value_<br>
**curScrLS** - The lifetime counter for the LCD Screen (time in seconds the Screen has been printed with) _This is the RAM value, not the EEPROM value and can be up to 30 seconds ahead of the EEPROM Value_<br>
**curVatLS** - The lifetime counter for the FEP film in the vat (time in seconds the FEP has been printed with) _This is the RAM value, not the EEPROM value and can be up to 30 seconds ahead of the EEPROM Value_<br>

### readFSInfo
_readFsInfo_ returns a JSON string representing the status of the LittleFS filesystem of the ESP8266 as below:
```json
{
    "class": "fsInfo",
    "tfsB": 3121152,
    "ufsB": 1245184
}
```
**tFsB** - Total Filesystem size in bytes <br>
**uFsB** - Filesystem Used space in bytes <br>

### readFSList

_readFSList_ is the data feed provided to list the file system on the ESParaSite.

the format is below:
```json
[{"fName":"foo.txt","fSize":5120},{"fName":"home.html","fSize":493},{"fName":"home.js","fSize":6533}]
```
Due to the way the HTTP and JSON libraries handle chunking data, it is necessary to run 2 regexes against the output to eliminate extraneous "null" and "][" characters. Here is a Javascript Example:

```javascript
 var raw = raw.replace(/(null)/g, ""); 
 var raw = raw.replace(/(\]\[)/g, ","); 
 var data = JSON.parse(raw);
```
**fName** - The filename (up to 32 characters).<br>
**fSize** - The filesize in Bytes.<br>

### readGraphData

_readHistory_ is the primary data feed provided to graph data coming from the ESParaSite. 

_readHistory_ provides up to 40 datapoints - live data every 5 seconds for 30 seconds, 30 second averages for 5 minutes, 5 minute averages for 1 hour and 1 hour averages for 12 hours.

the format is below:

```json
[{"ts":1592323427,"at":24.39,"ah":53.74,"ct":23.5,"ch":44.4,"lt":24.21,"st":23.51,"lo":false},{"ts":1592327042,"at":24.34,"ah":53.84,"ct":23.5,"ch":44.5,"lt":24.17,"st":23.47,"lo":false}]
```
Due to the way the HTTP and JSON libraries handle chunking data, it is necessary to run 2 regexes against the output to eliminate extraneous "null" and "][" characters. Here is a Javascript Example:

```javascript
 var raw = raw.replace(/(null)/g, ""); 
 var raw = raw.replace(/(\]\[)/g, ","); 
 var data = JSON.parse(raw);
```
**ts** - A Unix epoch64 value for the UTC time of the request. <br>
**at** - The current ambient temperature in Celsius. <br>
**ah** - The relative ambient Humidity as a percentage. <br>
**ct** - The current chamber temperature in Celsius. <br>
**ch** - The relative chamber Humidity as a percentage. <br>
**lt** - The current LED temperature in Celsius. <br>
**st** - The current Screen temperature in Celsius. <br>
**lo** - The current on/off status of the LED Array. <br>

### readI2C

_readI2C_ returns a JSON string representing data about the I2C Bus and Sensors attached as below.
```json
{
    "class": "i2c",
    "sdaPin": 4,
    "sclPin": 5,
    "dhtExist": true,
    "bmeExist": true,
    "mlxExist": true,
    "siExist": true
}
```
**sdaPin** - The ESP8266 GPIO pin assigned to SDA (Serial Data) <br>
**sclPin** - THe ESP8266 GPIO pin assigned to SCL (Serial Clock) <br>
**dhtExist** - a flag set at boot that indicates if a DHT12 Temperature Sensor (Chamber Sensor) is attached and responding. <br>
**bmeExist** - a flag set at boot that indicates if a BME280 Temperature Sensor (Ambient Sensor) is attached and responding. <br>
**mlxExist** - a flag set at boot that indicates if a MLX90164 Temperature Sensor (Optics Sensor) is attached and responding. <br>
**siExist** - a flag set at boot that indicates if an SI1145 UV Sensor is attached and responding. <br>

### readNetwork

_readNetwork_ returns a JSON string representing data about the ESParaSite's Networking configuration
```json
{
    "class": "network",
    "ssid": "mxbnet",
    "rssi": "-62",
    "ipAddr": "172.16.0.106",
    "mdnsS": "1",
    "mdnsN": "esparasite"
}
```
**ssid** - The SSID of the currently connected WiFi network. <br>
**rssi** - The RSSI signal strength in dB for the ESP8266's WiFi. <br>
**ipAddr** - The IP address of the ESParaSite. <br>
**mdnsS** - Boolean integer value which indicates if mDNS is enabled. <br> 
**mdnsN** - The mDNS name of the ESParasite. _<mdnsname>.local_ <br>

### readOptics

_readOptics_ returns a JSON string representing data from the IR temperature Sensor and the UV sensor as below:
```json
{
    "class": "optics",
    "timestamp": 726,
    "uvIdx": 0.02,
    "visLux": 260,
    "irLux": 255,
    "ledTempC": 25.15,
    "scrTempC": 24.65
}
```
**timestamp** - The 'timestamp' value is a Unix epoch64 value for the UTC time of the request. <br>
**uvIdx** - The UV Index observed in the path of the LED array <br>
**visLux** - The raw visible light reading in lux (See SI1145 datasheet) <br>
**irLux** - The raw infrared light reading in lux (See SI1145 datasheet) <br>
**ledTempC** - The temperature at the LED array in Celsius. <br>
**scrTempC** - The Temperature of the LCD Screen in Celsius. <br>

### readStatus

_readStatus_ returns a JSON string representing data used to create the Status Page of the GUI as below:
```json
{"lwts":"1592365552","prls":"24342427","scrls":"47730","vatls":"47730","ledls":"47730","castc":"24.75"}
```
**lwts** - The Unix epoch64 value for the UTC timestamp of the last EEPROM Write. <br>
**prls** - The lifetime counter for the printer (time in seconds the ESParaSite has been running). <br>
**ledls**  - The lifetime counter for the LED Array (time in seconds the LED has been printing) <br>
**scrls** - The lifetime counter for the LCD Screen (time in seconds the Screen has been printed with) <br>
**vatls** - The lifetime counter for the film in the vat (time in seconds the film has been printed with) <br>
**castc** - The current temperature inside the printer case - Provided by the temperature sensor on the RTC Module.<br>

### resetLedLife

_resetLedLife_ - is an api call created to allow for resetting the LED life counter.  

It must be passed an argument _reset=true_ in order to perform the reset. Example:
`http://esparasite.local/api?resetLedLife=&reset=true`

### resetScreenLife

_resetScreenLife_ - is an api call created to allow for resetting the Screen life counter.  

It must be passed an argument _reset=true_ in order to perform the reset. Example:
`http://esparasite.local/api?resetScreenLife=&reset=true`

### resetVatLife

_resetVatLife_ - is an api call created to allow for resetting the Vat life counter.  

It must be passed an argument _reset=true_ in order to perform the reset. Example:
`http://esparasite.local/api?resetVatLife=&reset=true`

### setRtcClock
_setRtcClock_ - is an api call created to allow for resetting the RTC Clock.  

It must be passed an argument _timestamp=\<epoch64\>_ in order to perform the reset. Example:
`http://esparasite.local/api?setRtcClock=&timestamp=1592449472`