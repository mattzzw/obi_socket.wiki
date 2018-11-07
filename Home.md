# Welcome to the obi_socket wiki!

- [Hardware](#hardware)
- [Adding Connections](#adding-connections)
- [Flashing the Device](#flashing-the-device)
----

## Hardware

- ESP8266 WROOM-02 module

| Port | Desc. |
|------|--------|
| IO5  | On/Off switch |
| IO12 | red LED |
| IO13 | green LED |
| IO4  | relay |

PCB top side

[[/images/pcb_top.jpg|PCB top side]]

PCB bottom side

[[/images/pcb_bottom.jpg|PCB bottom side]]

## Adding connections

As you can see, there is no obvious serial port connection available. 
But the designers were kind enough to provide connections on the bottom side of the pcb.

IO0 is required to be pulled to GND during reset in order to put the ESP into `UART download` mode.  

[[/images/pcb_bottom_notes.jpeg|PCB bottom side]]

## Flashing the device

- Connect serial port (RX/TX/GND) 
- Pull IO0 to GND during reset
- Optional - Backup flash

`esptool.py --port /dev/cu.usbserial --baud 460800 read_flash 0 2097152 orig_fw.bin`

- Erase flash: 

`sptool.py --port /dev/cu.usbserial-A603Y0LE -b 460800  erase_flash`

- Flash micropython: 

`esptool -p /dev/cu.usbserial -b 115200 write_flash 0 firmware-combined.bin`

This firmware image is based on micropython 1.9.4 and already includes [Picoweb](https://github.com/pfalcon/picoweb) as frozen byte code.
