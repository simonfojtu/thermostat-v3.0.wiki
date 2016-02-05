# Goal

* Create a room thermostat based on esp8266-12-q
* web interface
 * see current temperature and history
 * control week schedule
* break-out all IO pins to enable future expansions

## input
* 5V DC
* DS18B20 temperature sensor
* BMP 180 barometric pressure sensor
* DHT 11 humidity sensor

## output
* transistor to drive 5V relay

## on-board
* 5V to 3.3V regulator for ESP

## esp8266-12-q

* GPIO0 - pulled-up (10k), grounded for flashing
* GPIO15 - must be grounded
* CH_PD/EN - pulled-up (10k)
* RESET - pulled-up (10k) - button/jumper for reset

# ESP8266
[[esp8266-flashing-notes]]

# Stretch goals / dreams

* RFM69 transciever

## RFM69

* DIO0 - interrupt
* MOSI
* MISO
* SCK
* NSS - chip select
* ANA - antenna
* 3.3V power supply


# References

* [1] http://www.addicore.com/ESP8266-ESP-12-p/ad247.htm
* [2] http://www.instructables.com/id/Getting-Started-with-the-ESP8266-ESP-12/?ALLSTEPS