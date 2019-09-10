Welcome to the ESParaSite_TemperatureLogger wiki!
# ESParaSite Roadmap
v0.1 - Amebiasis - RELEASED
- Support DHT12 Temp Sensor
- Support MLX90614 Non-Contact Temp Sensor
- Support SI1145 UV/Light/IR Sensor
- Support DS3231 Real-Time Clock
- Proof-of-Concept for Sensor data - dumped to Serial Console
- Proof-of-Concept for ESP8266 webserver

v0.2 - Bed Bugs - RELEASED
- Add Support for BME280 Temp Sensor
- Expose all data via http interface
- Create http interfaces for sensor groups (i.e. PrintChamber, Optics, Case, Ambient)
- Add GET-only RESTful interface with JSON returns //Brought Forward from v0.3!!!!!

v0.3 - Crabs - RELEASED
- Migrate to Platform.io

v0.4 - Diphyllobothriasis - MVP!  RELEASED!
- Store 3 time counters on RTC board's EEPROM chip (Total Lifetime, Screen Lifetime (Resettable) and LED Lifetime(Resettable))

v0.5 - Echinococcosis
- add PUT RESTful capabilities for RTC programming, Screen and LED Counter Reset

v0.6 - Fascioliasis
- Javascript GUI for monitoring

v0.7 - Giardiasis
- Historical data logging.

FUTURE - 
- EEPROM Fallback in case of corruption
- Add control for Print Chamber Heater 
- Add Resin Sensor (looking for a method to do this.)
- Lithium battery or super cap to prevent EEPROM corruption due to power off during write. (High cost, High Effort, Low yield)
