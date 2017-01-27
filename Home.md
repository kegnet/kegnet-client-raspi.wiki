***

* [Raspberry Pi Software Install](wiki/Install) 
* [Pourd Software](wiki/pourd)
* [KegNet Client Software](wiki/kegnet-client)
* [KegNet Server REST API](wiki/rest-api-v2)
* [Raspi Adapter Daughter Board Hardware](wiki/raspi-adapter)
* [GPIO Pin Assignment](wiki/GPIO)

***

# Overview of the KegNet Client #

KegNet tracks the temperature and volume of beer in a keg, including every pour, and posts this info to a Facebook-like website for your kegerator.  

The KegNet client consists of a small, cheap, internet connected computer attached to a liquid flow meter and a temperature sensor.  This allows it to constantly track beer consumption and refrigerator temperature, which is then transmitted to the central KegNet servers for processing and display.

The main KegNet website is [www.kegnetwork.com](http://www.kegnetwork.com)

## Images ##
![](https://raw.githubusercontent.com/kegnet/kegnet-client-raspi/master/collateral/kegnet-raspi-kit-r3.jpg)
![](https://raw.githubusercontent.com/kegnet/kegnet-client-raspi/master/collateral/flow-meter.jpg)
![](https://raw.githubusercontent.com/kegnet/kegnet-client-raspi/master/collateral/kegnet-raspi-board-r3-bottom.jpg)

* [KegNet unit assembled](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-kit-r3.jpg)
* [Flow Meter](https://github.com/kegnet/kegnet-client/blob/master/collateral/flow-meter.jpg)
* [Daughter Board](https://github.com/kegnet/kegnet-client/blob/master/collateral/kegnet-raspi-board-r3-bottom.jpg)

## Hardware ##

* [Raspberry Pi Model B](http://downloads.element14.com/raspberryPi1.html?COM=raspi-group) - $35 from Newark Element 14
* [KegNet Raspberry Pi Adapter Daughter Board](wiki/raspi-adapter) - (~$10 custom designed)
* [SF 800 Low Pressure Flow Meter](http://www.swissflow.com/sf800.html) - $60 + $20 S&H from Swissflow
* [Waterproof Digital Temperature Sensor](http://adafruit.com/products/381) - $10 from Adafruit
* [Minimum 4G class 10 SD Card](http://amzn.com/B003VNKNEG) - $8 to $10 from Amazon
* [USB Wall Charger](http://www.monoprice.com/products/product.asp?c_id=108&cp_id=10851&cs_id=1085101&p_id=8857&seq=1&format=2) - $6 from Monoprice
* [Micro USB Cable](http://www.monoprice.com/products/product.asp?c_id=103&cp_id=10303&cs_id=1030307&p_id=4868&seq=1&format=2) - $1 from Monoprice
* [3.5mm Extension Cables](http://www.monoprice.com/products/product.asp?c_id=102&cp_id=10218&cs_id=1021808&p_id=648&seq=1&format=2) - $1 from Monoprice

#### Optional Hardware ####

* [Miniature USB Wifi Adapter](http://www.monoprice.com/products/product.asp?c_id=105&cp_id=10501&cs_id=1050108&p_id=8072&seq=1&format=2) - $8 from Monoprice

## Operating System ##

* [ArchLinux ARM](http://archlinuxarm.org/) - Download from [archlinuxarm.org](http://archlinuxarm.org/platforms/armv6/raspberry-pi)

## Custom Software Components (This repository) ##

* [pourd](wiki/pourd) - The pour daemon, captures beer pours using the flow sensor
* [kegnet-client](wiki/kegnet-client) - The KegNet client daemon - transmits temperature and pours to the KegNet servers

Client software should be simple, efficient, minimalistic, and rely on operating system provided facilities as much as possible.