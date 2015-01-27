
###Take apart and examine the maplin tipping bucket rain gauge.  
ref http://www.maplin.co.uk/p/maplin-replacement-rain-gauge-for-n25frn96fyn96gy-n77nf £4.99
How much water makes it tip?

* What area is the funnel top?
* So how many mm rain makes it tip?
* Can you see how switch works ... reed switch

###Raspberry Pi Python Computer programming / algorithm
[[detail notes]]
1.  whenever the switch voltage falls
1.  add bucket volume to totvolume

1.  whenever timer reaches 5 minutes 
1.  locally record time and totvolume
1.  reset totvolume=0  

1.  whenever timer reaches 2 hours
1.  send locally cached data to google spreadsheet


###Power budget:
Can we make the whole thing self contained.... power required is 0.5A at 5V = 2.5W.  24 hr per day.  7 days.
Powering from a 12V battery would be approx 0.25A.  => 6Ah per day.  42Ah for the week.
Solar panel 10W + regulator ...

or 2 battery, remote charge, swap regularly ...

panel, regulator, fuse, cig lighter socket, usb charger adapter, usb lead, pi.


###Internet Connectivity 
: 3g dongle, wifi, ethernet, move the sd card ...

###Housing and Placement
 
###Data analysis / graphs etc
ref https://learn.adafruit.com/dht-humidity-sensing-on-raspberry-pi-with-gdocs-logging/overview

###Availability Monitoring

###Other Gauges / Sensors:
1. wind speed (pulse count)  ref http://www.maplin.co.uk/p/maplin-replacement-anemometer-for-n25fr-n76nf £2.49
2. temperature (bit banged GPIO serial) dht11  ref https://learn.adafruit.com/dht-humidity-sensing-on-raspberry-pi-with-gdocs-logging/overview
3. light level (ADC) Light Dependant Resistor (LDR)
4. humidity  (bit banged GPIO serial) dht11
5. 12V battery monitor (ADC) voltage divider
6. wind direction ?

ADC MCP3008 SPI interface to Pi


Weather sensors ref : [[https://www.sparkfun.com/datasheets/Sensors/Weather/Weather%20Sensor%20Assembly..pdf]]