

## Hardware

[[/images/bw-shp2/bw-shp2.jpg| width=400px]]

To open the case you will need a triangular bit (2,3mm).

[[/images/bw-shp2/screw.jpg| height=200px]]

PCB revision is 3.3

The design is based on the ESP8266-S3 module with 1MB flash ([Datasheet](https://fccid.io/2AKBPESP8266-S3/User-Manual/User-Manual-3594791)).

Pinout of the ESP8266-S3:

| left |  | right |  |
|------|--|-------|--|
| TOUT | | EN | |
| IO12 | SEL Pin HJL-01 | IO14 | CF1 Pin HJL-01 |
| IO15 | relay [see note below] | IO13 | button (low act.) |
| IO2  | blue LED (low act.) | IO0  | red LED (low act.) |
| IO5  | CF Pin HJL-01 | IO4 |  |
| TXD  |  | RXD |  |
| GND  |  |3v3  |  |

The relay is an low active opener. That means without power the socket is `on`. Only when the socket is started, the relay is switched `off` actively. (low active opener = high active closing switch)

Power meter chip is marked with HJL-01, 1749CYH, D797480E. It seems to be functional equivalent to 
 HLW8012 or BL0937 (minus different resistor values leading to different ratios.
See https://github.com/xoseperez/espurna/commit/cb63e2659bf80ef943dee1ac4019e52f029056f7

### PCB Top Side

[[/images/bw-shp2/pcb_top.jpg|PCB top side]]

### PCB Bottom Side

[[/images/bw-shp2/pcb_bottom.jpg|PCB bottom side]]

## Powering the Device

I'm using 5V to the input pin of the AMS1117 3v3 LDO.
You can also connect 5V to the pin of the relay (marked on the  bottom side picture of PCB).

[[/images/bw-shp2/5v-supply.jpg|width=200px]]

Feeding 3v3 directly to Pin 3v3 will also work fine.

## Adding a Serial Interface

[[/images/bw-shp2/cables.jpg|width=400px]]

## Flashing the Device

