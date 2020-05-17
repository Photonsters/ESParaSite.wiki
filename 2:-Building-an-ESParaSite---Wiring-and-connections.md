_Note: This will eventually have pictures_
# Minimum Viable BOM

An ESParaSite MUST consist of the follow 3 elements in order to provide basic functionality.
* ESP8266 board
* DS3231 RTC module with EEPROM
* SI1145 Light sensor

# Getting Started

Aside from the parts mentioned in Chapter 1 - <https://github.com/Photonsters/ESParaSite_TemperatureLogger/wiki/1:-What-you-need-and-where-to-find-it> you will need the following:

* Soldering Iron and soldering supplies
* Moderate soldering skill
* 3/16 or 5mm drill
* External casing for BME280 Sensor Module
* hot glue or mounting tape

# Connectivity and assembly

The sensors will be located as follows:

* DHT12 and Pull up resistors - Inside print chamber - right side, on rail, midway up (careful not to foul the movement of the build plate carriage)
* BME280 Environmental Sensor - Outside on back of printer in some sort of protective enclosure that allows air flow.
    * For Example: <https://www.thingiverse.com/thing:3353439>
* SI 1145 - This sensor will need to be mounted INSIDE the light path.
    * For the Classic photon you may have two options
        * Mount on the inside of the reflector cone near the top or near the LED Assembly where it will neither block airflow nor cast a shadow.
        * Drill a small (1/4" or 6mm) hole in the reflector near the bottom or top and mount with mounting tape or hot glue, ensuring nothing shorts or * touches the metal.
    * For the EPAX X-1 - (TBD)
    * For the Elegoo Mars - (TBD)
    * For the Kelant - (TBD)
* MLX90614 - This sensor should be mounted as close to the LED as possible and the aperture should point directly at the Mask LCD (preferable center screen)
    * For the Classic photon there is space on the LED assembly that can be used to mount the sensor, being careful not to short anything or foul the LEDs.  This may require a minor trim of the Reflector Cone to allow the wires to pass.
* RTC Module and ESP modules that do not utilize the ESP-01 socket - There is a good amount of space in the enclosure on the right side of the unit and rear of the unit.

## Notes on soldering

* DHT12 and pull up resistors - It is critical to the function of the sensors that the DHT12 be both last in line AND have resistors connected from SDA and SCL to V+ (pull-up resistors). I can tell you from experience that NOT doing this leads to errors and instability. Some DHT12 boards include pull up resistors, mine did not.  you can either wrap the resistor leads and solder as described below, or many maker have small circuit prototyping boards that could be used to connect the sensors, resistors and signal wires.
* Some of the modules come with headers pre-installed. If you are reasonably proficient with a soldering iron you should be able to wrap the wires around the pin , solder them and heat shrink them. Otherwise you may need to de-solder the header and connect the wires directly.
* for ESP01-style connections, I recommend using a double sided male header that allows you to plug into the ESP port and "stack" another female header for connecting the sensors.
* If you want to get fancy, you can crimp 2.54mm connectors and build a cable assembly and avoid most of the soldering.
* you will notice a grey wire that runs along the diagram. If your cable is shielded and has a bare "Drain" wire you will want this wire to be connected all the way through the length. It will not connect to any sensors but only connecting to the metal chassis at the very end.  In this way it acts as a sort of "antenna" directing interference to the ground. If you do not have a drain wire in your cable, this step is unnecessary.
* It is strongly suggested that you use headers to allow easy disconnection of the ESP8266 for programming. The ESP12 and NodeMCU boards have onboard USB and can be programmed in-circuit as long as the port is accessible. 

Following the below diagram for wiring, you will need to cut the cable to the appropriate length to locate sensors appropriately. Click the image to see a bigger view

----

[![ESParaSite Wiring Diagram](https://raw.githubusercontent.com/Photonsters/ESParaSite_TemperatureLogger/master/Docs/Images/ESP%20para-site_bb.png)](https://raw.githubusercontent.com/Photonsters/ESParaSite_TemperatureLogger/master/Docs/Images/ESP%20para-site_bb.png)