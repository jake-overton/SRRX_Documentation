
# nowRail Overview
nowRail is a project from a man in the UK, Simon Coward. He developed this as a solution for his frustration with the abundant wiring needed to support accessories on his DCC layout. It was only released fully in the past year or so, but he updates it regularly.

His philosophy on the software is that it is open source and simple to maintain for the average user that understands Arduino and ESP32 microcontrollers. You don't need to be a programmer, though of course it can help if you want to customize it.

He also believes that versions should not make earlier versions obsolete. If you have something running on version 1.0, if you need some capability that is in version 2.0, they should work with each other without breaking.

The software is built on the feature of the ESP32 mcu which supports what Expressif calls ESP-Now protocol that runs peer-to-peer over wifi 2.4GHz band. nowRail supports all hardware that ESP-Now does, including Arduinos, as long as it has a wifi shield attached.

# SRRX Implementation plan
The biggest benefit that I see is that is a simple and effective way to integrate accessories into a layout with a minimum of extra wiring. I still need a 12VDC bus, mostly because some things may not in fact work as expected, but also because many of the accessories need external power that the ESP can't provide. Another side benefit is that it is totally separate from but integrates well with the DCC-EX command station.

One aspect of my original plan for the East leg was to have I2C connections for turnouts and perhaps signaling. The wires would be too long for this to work with direct connections, consequently I was looking at using the SparkFun QwiicBus EndPoint boards (PCA9615) over Cat5e. This didn't negate the need for wiring long stretches, but simply added robustness, some hardware cost and some complexity.

With nowRail, I can add as little or as much as I care to. The ESP32 boards are extremely flexible (and more capable than the Arduinos) with what it can handle. I have a test setup to provide mp3 ambient sound for instance. 

Actually, the CSB1 itself is ESP32 based. The protocol allows for making accessories both rail related and not, available for the command station, the wireless throttle, and JMRI to see and manipulate. LEDs on a panel can be toggled using either EX-RAIL or nowRail. thee is considerable overlap in these two programming environments. I plan to use EX-RAIL as it stands, controlling the tortoises in the North leg, and nowRail in the East.

Things I plan to do with accessories, regardless of which protocol, is to have buildings and streets lit, continue to use turnouts, whether tortoise or servo based, sound effects where appropriate. One fun thing with sound is that since I will have the quartet singing in town, periodic songs or tags will be played. I will also probably have announcements at the station as to arriving or departing of the Valley Flyer. The mountain will not be neglected. I plan to have elk/moose, smaller animals and insect sounds in the National Park. Level crossing bells and train whistles are also appropriate. None of these were going to be easy to do with DCC-EX.

One of the other jobs I would like to have it do is handle the mimic panel and its associated toggles and LED status lights.

Inspired by some of Simon's videos, I have ordered a touch panel and neopixels to make a mimic panel that uses touch rather than momentary switches to change turnouts. It will also update any updates that come from DCC-EX commands as well.



