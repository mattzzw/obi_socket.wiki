## Creating your own flash image

I found this adafruit howto to be very helpful:

[ESP8266 & MicroPython SDK Virtual Machine](https://github.com/adafruit/esp8266-micropython-vagrant)

## Baking in modules into frozen bytecode

- clone [picoweb](https://github.com/pfalcon/picoweb)
- clone the [micropython-lib](https://github.com/micropython/micropython-lib)
- copy modules (picoweb, uasyncio, umqtt robust & simple) into ~/micropython/ports/esp8266/modules


