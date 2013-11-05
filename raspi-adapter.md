# KegNet Raspberry Pi Adapter Daughter Board #

The adapter daughter board is a custom designed printed circuit board with soldered components for the purpose of easy hookup of the temperature sensor and flow meter to a Raspberry Pi board.

The current version is R3, which includes ports for 1 temperature sensor and 2 flow meters.  R3 also includes a single LED as a ready indicator.

## Images ##

* [PCB Drawing](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-board-r3.png)
* [Board Image Top](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-board-r3-top.JPG)
* [Board Image Bottom](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-board-r3-bottom.jpg)
* [Circuit diagram](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-r3.sch.png)
* [With Raspi and cables](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-kit-r3.jpg)

## Design ##

* The PCB was designed using [ExpressPCB's](http://www.expresspcb.com/) free software on Windows
* [ExpressPCB Schematic](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-r3.sch)
* [ExpressPCB Drawing](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-r3.pcb) (linked to schematic)
* There is a hole aligned specially with a hole in the Raspi to allow for a supporting brace
* The board is specially designed as slim and low as possible to fit in most existing Raspi cases
* Most components are mounted on the bottom of the board to reduce height
* R3 uses 5V power, R2 used 3.3V

## Hardware ##
* The board connects to the Raspi's 26-pin GPIO header
* There are 3 3.5mm audio jacks used for both temperature and flow meter connections
* The flow meters require a 2.2K ohm pull-up resistor (based on 5V)
* The temperature sensor requires a 4.7K ohm pull-up resistor
* The LED requires a 180 ohm resistor
* There is also 0.1uF capacitor
* Components were sourced from [Digikey](http://www.digikey.com/) and [Newark](http://www.newark.com/)

## Manufacturing

* ExpressPCB, but we'll need a lower-cost vendor in the future

<pre>
ExpressPCB
PO Box 22956
Santa Barbara, CA 93121-2956
support@expresspcb.com
</pre>
 
<pre>
Date:   3/11/2013 1:15:04 PM (PST)
Order:  FFMK-6292-T
Type:   Standard Service
Order:  4 printed circuit boards and shipping 83.06
</pre>

<pre>
Date:   3/19/2013 11:15:06 AM (PST)
Order:  CNPJ-6300-P
Type:   Standard Service
Order:  10 printed circuit boards and shipping $101.79
</pre>

<pre>
Date:	9/21/2013 10:15:03 AM (PST)
Order:	JUBB-6486-H
Type:	Standard Service
Order:	10 printed circuit boards and shipping $101.79
</pre>
