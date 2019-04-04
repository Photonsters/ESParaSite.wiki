Welcome to the ESParaSite_TemperatureLogger wiki!
# ESParaSite Roadmap

v0.2 
- Add Support for BME280 Temp Sensor
- Expose all data via http interface
- Create http interfaces for sensor groups (i.e. PrintChamber, Optics, Case, Ambient)

v0.3
- Store 3 time counters on RTC board's EEPROM chip (Total Lifetime, Screen Lifetime (Resettable) and LED Lifetime(Resettable))
- Add GET-only RESTful interface with JSON returns

v0.4
- add PUT RESTful capabilities for RTC programming, Screen and LED Counter Reset
- Add Resin Sensor
