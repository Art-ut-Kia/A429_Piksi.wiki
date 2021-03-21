## Architecture
Main components included in an A429_piksi:

<img src="https://raw.githubusercontent.com/Art-ut-Kia/A429_Piksi/master/wiki%20illustrations/A429%20Piksi%20components.png" width="800">

- The [Piksi-Multi](https://www.swiftnav.com/piksi-multi) is powered by the [28V/5V DC converter](https://gaia-converter.com/index.php/prod/high-reliabity-dc-dc-converters?id=263) installed on the NAVEOL-NAV429 arduino shield. It's RF input (an MMCX socket on the PCB) is routed, via [a short (15cm) MMCX-TNC adapter](https://www.google.com/search?q=MMCX+TNC+pigtail&tbm=isch&ved=2ahUKEwju7-KRiZ3oAhXS_4UKHeORCRwQ2-cCegQIABAA&oq=MMCX+TNC+pigtail&gs_l=img.3...25213.27211..27909...0.0..0.77.491.7......0....1..gws-wiz-img.OO5dyuttGNU&ei=zW5uXq7VJNL_lwTjo6bgAQ&client=firefox-b-d), to the front face of the enclosure. It communicates with the arduino uno via an UART full duplex link without any flow control (RX and TX signals only). Some other signals link the Piksi-Multi and the Arduino-Uno (marked "GPIO" in the diagram). They are described later.
Last, the other Piksi's UART is routed to a small connector that can be connected to a PC via an USB<=>UART adapter. With the PC running the "Swift Console" software, such arrangement permits handy troubleshooting.
- The [arduino uno](https://www.google.fr/search?q=arduino+uno+clone&source=lnms&tbm=isch&sa=X&ved=2ahUKEwi5rM2uip3oAhUQFRQKHVcFASMQ_AUoAnoECAwQBA) is also powered by its shield. Take care with USB interface powering mode: the Piksi-Multi drains about 600mA from a 5V power supply that a usual PC USB port cannot provide. Hence reprogramming the arduino will require **first** to power the unit from the 28V network and **then** to connect the USB cable (or to open the unit enclosure and disconnect the Piksi-Multi connector). If this procedure is not followed, programming shall not work and, at worst, something might be damaged. 
- The [NAVEOL-NAV429](http://www.naveol.com/index.php?menu=product&p=3) shield exchanges with the Arduino-Uno via a SPI link. It is interconnected with the front panel SUB-D25 connector with a 25-conductor ribbon cable. 

Interconnection of components:

<img src="https://raw.githubusercontent.com/Art-ut-Kia/A429_Piksi/master/wiki%20illustrations/Piksi429_arch.png" width="800">