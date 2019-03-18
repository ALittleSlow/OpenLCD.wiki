See the SparkFun/OpenLCD master fork for more. This just covers departures from that branch.

Special Commands

| command | decimal | hex | description |
|:-:|:--:|:----:|:---------------------------|
| S | 83 | 0x?? | Puts SerLCD to sleep. Currently all it does is set the brightness to 0, reducing power by about 75% compared to 100% brightness. TODO: Followed by a byte. If 0, puts SerLCD to sleep immediately. A 0 value is never saved to EEPROM. If 1-60, number of seconds before sleeping. If 61-240, number of minutes minus 60 before sleeping (i.e.), 241 to 255 reserved. |
| W | ?? | 0x?? | TODO: Sets wakeup conditions. Bitmask. Bit 0: on timer if set. Bit 1: On I2C Address match if set. Bits 2-7: reserved.
| f | ?? | 0x?? | TODO: Turns off saving changes to flash memory (to reduce write cycles on flash memory)|
| F | ?? | 0x?? | TODO: Turns on saving changes to flash memory (to reduce write cycles on flash memory)|
| E | ?? | 0x?? | TODO: Followed by an int and a byte, updates byte at EEPROM address int. Allows clients to take advantage of unused EEPROM on the SerLCD. Be careful not to overwrite EEPROM used by the firmware|
| e | ?? | 0x?? | TODO: Followed by an int and a byte, reads byte from address int|
