Introduction
============

This is a port of OpenWrt for the 3JTech FWT AP MD910 device, which is a cellular wireless router with an integrated modem, likely distributed by cellular operators as CPE for fixed wireless broadband customers.

This is not a very attractive target, as not only is this device very old, but also not very capable (RT5350, 32MB RAM, 4MB flash). This port is almost finished, it just needs a little more work before I'd personally consider it "upstreamable", but since this device only has 4MB of flash, it can barely run 19.07, and newer versions won't make it any easier, so it might not be possible to upstream this device. I might try to get it upstream one day.

Hopefully this port will be useful to others.

Hardware details
================

* SoC: Ralink RT5350
* RAM: 32MB
* Flash: 4MB SPI NOR
* Wireless: integrated RT5350 802.11n

Apparently, this device can be ordered with a variety of modems, so the model you get probably varies depending on your region or operator. Mine has a Longsung U6100 HSUPA modem, yours may vary.

The modem is connected to the applications processor via a USB interface, so it works just like one of those little dongles, in terms of software. It also has some kind of digital audio interface (PCM or I2S) to a Silabs SLIC IC, which provides the FXS feature.

It has a single 10/100 Ethernet port.

The serial port is a 4 pin header, located between 2 electrolytic capacitors, behind the reset button.

Pinout is (top = left):
1. VCC
2. RX
3. TX
4. GND

Logic level is 3.3V. Speed is 57600 baud, 8 data bits, 1 stop bit, no parity.

Installation instructions
=========================

