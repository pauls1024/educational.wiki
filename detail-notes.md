Power saving on Raspberry Pi for solar powered install:

1. turn off the hdmi controller (When testing Rasp Bv2 Current at 12V battery went from 240mA to 200mA)
ref [[https://glframebuffer.wordpress.com/2013/08/28/raspberrypi-how-to-turn-off-hdmi-from-raspberry-pi/]]
use videocore GPU command  to switch off or on HDMI service thus saving valuable watts :)

Switch on
```
“/opt/vc/bin/tvservice -p”
```
Switch off
```
“/opt/vc/bin/tvservice -o” 

```
2. use a model A+ instead of a rasp B or B+.  The + models use much better regulators.  A+ uses ~100mA whereB uses 360mA ref [[http://raspi.tv/2014/raspberry-pi-a-how-much-power-does-it-need]]
3. Use better regulator to get from 12V down to 5V... I am using a cheap cigarette lighter USB adapter... guessing it is linear and 40% efficient, generating loads of wasted heat...A switchmode regulator / UBEC with 5V output is >90% efficient 


##Very Rough Power Budget
Stuff I have available eg from boat:
* 10W solar panel
* 12Ah deep cycle battery
* solar regulator / battery monitor
* Pi B+ rev2

Assuming 250mA at 12V drawn by the Pi B, and 50% discharge of 12 V battery, and 40% regulator efficiency... then I get:

(12Ah *50%) / 250mA = 24 hr.

Assuming switchmode UBEC @ 90% efficiency => 48 hr

Assuming Pi A+ & UBEC @90% efficiency => 2 days * 3 = 6 days

If 10W solar panel delivers 300mA at 12V for 2 hours per day then I get 0.6Ah per day giving additional 3Ah in 5 days.  

So if 6Ah of battery capacity gave me 6 days usage then I use 1Ah per day... if I charge 0.6Ah per day then I use 0.4Ah per day from the battery, so if I start with 6Ah on the battery and use 0.4Ah per day then I would get 6/0.4 days = 14 days using the UBEC, the Pi A+, a 12Ah battery and a 10W panel

##Pi A+ config & Program
start in commandline (no X GUI), disable HDMI display
USB wifi on only when sending burst of data?
start monitor program on boot, start sshd on boot?

every 30 mins:
turn on relay to turn on power to monitor board power each 30 mins to take samples of light, battery voltage, temperature
monitor interrupts from rainfall gauge continuously every 30 mins send check the rainfall counter and rest it 
append latest readings to local CSV file
every 30 mins connect to wifi
set clock when connected to wifi
send latest data samples when connected to wifi
