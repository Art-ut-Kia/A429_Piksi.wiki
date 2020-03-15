# Piksi Multi with ARINC 429 interface

## Architecture
Main components included in an A429_piksi:
<img src="https://raw.githubusercontent.com/Art-ut-Kia/A429_Piksi/master/wiki%20illustrations/A429%20Piksi%20components.png">

- The [Piksi-Multi](https://www.swiftnav.com/piksi-multi) is powered by the [28V/5V DC converter](https://gaia-converter.com/index.php/prod/high-reliabity-dc-dc-converters?id=263) installed on the NAVEOL-NAV429 arduino shield. It's RF input (an MMCX socket on the PCB) is routed, via [a short (15cm) MMCX-TNC adapter](https://www.google.com/search?q=MMCX+TNC+pigtail&tbm=isch&ved=2ahUKEwju7-KRiZ3oAhXS_4UKHeORCRwQ2-cCegQIABAA&oq=MMCX+TNC+pigtail&gs_l=img.3...25213.27211..27909...0.0..0.77.491.7......0....1..gws-wiz-img.OO5dyuttGNU&ei=zW5uXq7VJNL_lwTjo6bgAQ&client=firefox-b-d), to the front face of the enclosure. It communicates with the arduino uno via an UART full duplex link without any flow control (RX and TX signals only). Some other signals link the Piksi-Multi and the Arduino-Uno (marked "GPIO" in the diagram). They are described later.
- The [arduino uno](https://www.google.fr/search?q=arduino+uno+clone&source=lnms&tbm=isch&sa=X&ved=2ahUKEwi5rM2uip3oAhUQFRQKHVcFASMQ_AUoAnoECAwQBA) is also powered by its shield. It can alternatively be powered by a PC via its USB interface. This permits to reprogram the Arduino without powering the host aircraft. The arduino was tinkered a little bit: a schottky diode was installed in its 5V input to avoid the Piksi-Multi to be powered by the PC USB's 5V (considering that a Piksi-Multi drains 600mA from a 5V power supply, it would collapse the USB supply).
- The [NAVEOL-NAV429](http://www.naveol.com/index.php?menu=product&p=3) shield exchanges with the Arduino-Uno via a SPI link. It is interconnected with the front panel SUB-D25 connector with a 25-conductor ribbon cable. 

Interconnection of components:
<img src="https://raw.githubusercontent.com/Art-ut-Kia/A429_Piksi/master/wiki%20illustrations/Piksi429_arch.png"
width="750">