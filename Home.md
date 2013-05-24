[Home](Home) | [Install](Install) | [pourd](pourd) | [kegnet-client](kegnet-client) | [GPIO](GPIO Pin Assignments)

# Overview of the KegNet Client #

The KegNet client consists of a small, cheap, internet connected computer attached to a liquid flow meter and a temperature sensor.  This allows it to constantly track beer consumption and refrigerator temperature, which is then transmitted to the central KegNet servers for processing and display.

## Hardware ##

* [Raspberry Pi Model B](http://downloads.element14.com/raspberryPi1.html?COM=raspi-group) - $35 from Newark Element 14
* KegNet Raspberry Pi Adapter Daughter Board - (Custom designed)
* [SF 800 Low Pressure Flow Meter](http://www.swissflow.com/sf800.html) - $60 + $20 S&H from Swissflow
* [Waterproof Digital Temperature Sensor](http://adafruit.com/products/381) $10 from Adafruit
* [Minimum 4G class 10 SD Card](http://amzn.com/B003VNKNEG) - $8 - $10 from Amazon
* [USB Wall Charger](http://adafruit.com/products/501) and Micro USB Cable - $5 - $10

#### Optional Hardware ####

* [Miniature USB Wifi Adapter](http://adafruit.com/products/814) - $12

## Operating System ##

* [ArchLinux ARM](http://archlinuxarm.org/) - Download from [raspberrypi.org/downloads](http://www.raspberrypi.org/downloads)

## Custom Software Components (This repository) ##

* [pourd](pourd) - The pour daemon, captures beer pours using the flow sensor
* [kegnet-client](kegnet-client) - The KegNet client daemon - transmits temperature and pours to the KegNet servers

Client software should be simple, efficient, minimalistic, and rely on operating system provided facilities as much as possible.