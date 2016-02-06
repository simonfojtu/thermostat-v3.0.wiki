* GPIO0 - pulled-up (10k), grounded for flashing
* GPIO15 - must be grounded
* CH_PD/EN - pulled-up (10k)
* RESET - pulled-up (10k) - button/jumper for reset

## A fatal error occurred: Invalid head of packet

try adjusting the values of ESP_RAM_BLOCK and ESP_FLASH_BLOCK in esptool.py [1](http://www.esp8266.com/viewtopic.php?f=6&t=2791&start=4)

ESP_RAM_BLOCK = 0x180

ESP_FLASH_BLOCK = 0x40 