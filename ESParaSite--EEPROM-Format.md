# About our Implementation
## ROM Information
* The AT24C32 EEPROM is structured with 4096 x 8 bit words. 
* Writing is performed on the page boundaries of 128 x 32 byte pages.
* The EEPROM is rated for 1 Million Write Cycles
## Round Robin Wear Levelling
* In current times, EEPROM is a type of flash memory (It is actually the reverse, but not important for this discussion) therefore each bit on an EEPROM Chip has a finite number of times you can perform a write to it, before it is no longer able to properly hold data.
* We will write the lifetime counters every 30s of real time. 
* If we write this data 24/7/365 we would burn out the EEPROM in 347 days or just under 1 year!
* In order to extend the life of the EEPROM chip, we will further divide the pages into 16 x 8 page 'segments'. The first 'segment' will be 'RESERVED' -- used to hold any non-resettable counters and will only be written at first boot (or if we add new counters in the future). 
* This will allow us to log 8 separate 32-bit values every 30s for over 14 years (Roughly half of Saturn's orbit)
* At each write, we will use the first 2 pages of each 'segment' for a 'write_timestamp'. Then, after writing the remaining values, we will shift to the next segment, thus spreading the writes out evenly across the memory cells in the  remaining 15 segments . 
* At boot time, we will read the 'write_timestamp' value from all 'segments' and compare to find the MRU. Then, we will read in the remaining pages from the MRU 'segment'.	
* As a side effect, the segments are only overwritten on the (NUMBER_OF_EEPROM_SEGMENTS - 1) cycle. If we encounter read errors, we will fall back to the segment immediately preceding the MRU. (not yet implemented as of v0.4)

# Definitions in codebase

In 'ESParaSite_Eeprom.cpp', we use the following definitions to give us flexibility to leverage other I2C EEPROM chips:
<br>  
#define NUMBER_OF_EEPROM_SEGMENTS (16)  
#define PAGES_PER_SEGMENT (8)  
#define BYTES_PER_PAGE (4)  
#define FIRST_SEGMENT_OFFSET (32)  
#define MAX_EEPROM_FORMAT_VERSION (1)  
<br>
<br>
The I2C_EEPROM Library called in 'ESParaSite_Eeprom.cpp' uses the following value:  
<br> 
#define MEMORY_SIZE 0x1000  

* Total bytes can be accessed AT24C32 = 0x1000 (maximum address = 0x0FFF)
* Total bytes can be accessed AT24LC64 = 0x2000 (maximum address = 0x1FFF)
<br>

NOTE:  In v0.6 and forward we will scan all known AT24CXX Series Addresses at startup and use the first valid address we find. Therefore, the below italicized is deprecated.  
<br>
_We leverage the following value to set the I2C address in both 'ESParaSite_Eeprom.cpp' and 'ESParaSite_Sensors.cpp':_  
<br>
_#define RTC_EEPROM_ADDR (0x57)_  
<br>
_*** As a note, the "Default" for this chip is 0x50 but it is determined by the way the chip is wired, on my DS3231 it is 0x57._
_(End Deprecation)_  
<br>
<br>
Additionally, there is one definition in 'ESParaSite_Core.cpp' that impact the EEPROM:  
<br>
#define EEPROM_WRITE_INTERVAL_SEC (30)
<br>
* EEPROM_WRITE_INTERVAL_SEC determines how often we update the EEPROM that contains the various lifetime counters. The value of 30s gives us over 13 years of EEPROM life.
* Reducing this value will burn out the EEPROM chip faster. Increasing it will increase the EEPROM life, but at the cost of a higher margin of error for the lifetime counters.
* The margin of error for the DEFAULT 30s Interval is ~2.5hours/year.

# Memory layout
### Reserved Segment  
Page  
Address &nbsp;&nbsp; Contents  
&nbsp; 0 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; first_on_timestamp MSB  
&nbsp; 1 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; first_on_timestamp LSB  
&nbsp; 2 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; empty  
&nbsp; 3 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; empty  
&nbsp; 4 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; empty  
&nbsp; 5 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; empty  
&nbsp; 6 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; empty  
&nbsp; 7 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; eeprom_format_version  

### Remaining Segments  
Page  
Address &nbsp;&nbsp; Contents  
&nbsp; 8 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; write_timestamp MSB  
&nbsp; 9 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; write_timestamp LSB  
10 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; empty (64-bit MSB)  
11 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; empty (64-bit LSB)  
12 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; screen_life_seconds  
13 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; led_life_seconds  
14 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; fep_life_seconds  
15 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; empty  
... (repeats NUMBER_OF_EEPROM_SEGMENTS - 1)

