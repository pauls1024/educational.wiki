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
3. Use better regulator to get from 12V down to 5V... I am using a cheap cigarette lighter USB adapter... guessing it is linear and 50% efficient ...