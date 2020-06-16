ESParaSite has an API that is accessible by pointing an HTTP client to:

_http://\<esparasite mDNS name\>.local/api?\<argument\>_

Only single arguments at a time are currently supported.

With 2 noted exceptions, the return values are parseable JSON.
<hr>
The following arguments are supported:<br>

### readAmbient

readAmbient returns a JSON string representing the Ambient Sensor Data as below:<br>

`{"class":"ambient","timestmp":1592332793,"ambTempC":24.33,"ambHumidity":54.38,"ambPressure":1008.47,"ambAltitude":37.79045}`

**timestmp** - the 'timestmp' value is a Unix epoch64 value for the UTC time of the request. <br>
**ambTempC** - the current ambient temperature in Celsius. <br>
**ambHumidity** - The relative Humidity as a percentage. <br>
**ambPressure** - the barometric pressure in millibars (hectopascals). <br>
**ambAltitude** - (Currently uncalibrated) altimeter value in metres above sea level. <br>

### readChamber

readChamber returns a JSON string representing the Print Chamber Sensor Data as below:

`{"class":"chamber","timestmp":1592337706,"cmbTempC":23.7,"cmbHumidity":44.6,"cmbDewpoint":10.94942}`

**timestmp** - the 'timestmp' value is a Unix epoch64 value for the UTC time of the request. <br>
**cmbTempC** - the current chamber temperature in Celsius. <br>
**cmbHumidity** - The relative Humidity as a percentage. (this sensor value is highly inaccurate and should not be used.) <br>
**cmbDewpoint** - The Print Chamber Dewpoint calculated from the Chamber Temperature and Chamber Humidity. 
