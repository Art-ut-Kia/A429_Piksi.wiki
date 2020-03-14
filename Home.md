# A429_Piksi how to

## Architecture
The following diagram depicts the components included in an A429_piksi.
- The Piksi Multi is powered by the 28V/5V DC converter installed on the NAVEOL NAV429 arduino shield. It's RF input (an MMCX socket on the PCB) is connected to a TNC socket secured to the front face of the enclosure via a short (15cm) MMCX-TNC adapter.
- The arduino is also powered by its shield. It can alternatively be powered by a PC via its USB interface. A schottky diode was installed in the 5V input of the arduino to avoid the Piksi to be powered by the PC USB's 5V (considering that a Piksi Multi drains 600mA from a 5V power supply, it would collapse the USB supply).

<img src="https://raw.githubusercontent.com/Art-ut-Kia/A429_Piksi/master/wiki%20illustrations/Piksi429_arch.png"
width="750">
