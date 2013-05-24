# KegNet Raspberry Pi Adapter Daughter Board #

The adapter daughter board is a custom designed printed circuit board with soldered components for the purpose of easy hookup of the temperature sensor and flow meter to a Raspberry Pi board.

The current version is R2, which includes ports for 1 temperature sensor and 2 flow meters.  R2 also includes a single LED as a ready indicator.

## Images ##

* [PCB assembled and unassembled](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-board-r2.jpg)
* [Circuit diagram](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-r2.sch.png)
* [With Raspi and cables](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-r2-assembled.jpg)

## Design ##

* The PCB was designed using [ExpressPCB's](http://www.expresspcb.com/) free software on Windows
* [ExpressPCB Schematic](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-r2.sch)
* [ExpressPCB Drawing](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-r2.pcb) (linked to schematic)
* There is a hole aligned specially with a hole in the Raspi to allow for a supporting brace
* The board is specially designed as slim and low as possible to fit in most existing Raspi cases
* Most components are mounted on the bottom of the board to reduce height
* R2 uses only 3.3V power, R1 used both 3.3V and 5V
** The SF800 flow meter wants 5V but appears to operate OK on 3.3V.)

## Hardware ##
* The board connects to the Raspi's 26-pin GPIO header
* There are 3 3.5mm audio jacks used for both temperature and flow meter connections
* The flow meters require a 1.47K ohm pull-up resistor (based on 3.3V)
* The temperature sensor requires a 4.7K ohm pull-up resistor
* The LED requires a 165 ohm resistor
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
Order:  4 printed circuit boards and shipping       83.06
</pre>

<pre>
Date:   3/19/2013 11:15:06 AM (PST)
Order:  CNPJ-6300-P
Type:   Standard Service
Order:  10 printed circuit boards and shipping       $101.79
</pre>
