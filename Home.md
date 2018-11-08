# Welcome to the obi_socket wiki!

- [Hardware](#hardware)
- [Adding a Serial Interface](#adding-a-serial-interface)
- [Flashing the Device](#flashing-the-device)
----

## Hardware

To open the case your best option is a tri-wing bit. Or a power drill.

The design is based around an ESP8266 WROOM-02 module

| ESP Port | Desc. |
|------|--------|
| IO5  | S1, On/Off switch |
| Reset | S2, reset |
| IO12 | red LED |
| IO13 | green LED |
| IO4  | relay |

### PCB top side

[[/images/pcb_top.jpg|PCB top side]]

### PCB bottom side

[[/images/pcb_bottom.jpg|PCB bottom side]]

## Adding a serial interface

As you can see, there is no obvious serial port connection available. 
But the designers were kind enough to provide connections on the bottom side of the pcb that are easy to solder.

In addition to `RX/TX/GND` (from top to bottom) you are going to need a wire connected to `IO0`.
`IO0` is required to be pulled to GND during reset (`S2`) in order to put the ESP into `UART download` mode. E.g. by briefly connecting it to the ESP8266 shield.

[[/images/pcb_bottom_notes.jpeg|PCB bottom side]]

I used breadboard jumper cables and some shrink tubing for isolation.

[[/images/pcb_top_wires.jpg|PCB with wires]]


## Flashing the device

- Connect serial port (RX/TX/GND) 
- Pull IO0 to GND during reset
- Optional - Backup flash
- I'm using `/dev/cu.usbserial` in the following commands, this may vary depending on the device you are using.

`esptool.py --port /dev/cu.usbserial --baud 460800 read_flash 0 2097152 orig_fw.bin`

- Erase flash: 

`esptool.py --port /dev/cu.usbserial --baud 460800  erase_flash`

- Flash micropython: 

`esptool -p /dev/cu.usbserial --baud 460800 write_flash 0 firmware-combined.bin`

If you are getting errors, try a lower baud rate (230400 or 115200).

This firmware image is based on micropython 1.9.4 and already includes [Picoweb](https://github.com/pfalcon/picoweb) as frozen byte code.
