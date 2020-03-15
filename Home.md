# Piksi Multi with ARINC 429 interface

## Architecture
Main components included in an A429_piksi:
<img src="https://raw.githubusercontent.com/Art-ut-Kia/A429_Piksi/master/wiki%20illustrations/A429%20Piksi%20components.png">
- The Piksi-Multi is powered by the 28V/5V DC converter installed on the NAVEOL NAV429 arduino shield. It's RF input (an MMCX socket on the PCB) is routed, via a short (15cm) MMCX-TNC adapter, to the front face of the enclosure. It communicates with the arduino uno via an UART full duplex link without any flow control (RX and TX signals only). Some other signals link the Piksi-Multi and the Arduino-Uno (marked "GPIO" in the diagram). They are described later.
- The arduino is also powered by its shield. It can alternatively be powered by a PC via its USB interface. This permits to reprogram the Arduino without powering the host aircraft. The arduino was tinkered a little bit: a schottky diode was installed in its 5V input to avoid the Piksi-Multi to be powered by the PC USB's 5V (considering that a Piksi-Multi drains 600mA from a 5V power supply, it would collapse the USB supply).
- The NAVEOL-NAV429 shield exchanges with the Arduino-Uno via a SPI link. It is interconnected with the front panel SUB-D25 connector with a 25-conductor ribbon cable. 

Interconnection of components:
<img src="https://raw.githubusercontent.com/Art-ut-Kia/A429_Piksi/master/wiki%20illustrations/Piksi429_arch.png"
width="750">