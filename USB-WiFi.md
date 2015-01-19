Edimax EW7811Un
Works OK in Raspbian... but on my Pi B v2 if you plug in the wifi dongle it reboots the Pi.  I think this is due to power consumption, could be dependant on the power adapter used?

Also by default the dongle is configured as a client side raher than server side device ... ie it will go into powersave mode and then you can no longer connect to a remote Pi.  The fix is to disable power save:
ref [[http://www.raspberrypi.org/forums/viewtopic.php?p=458761]]Try this. Make a file 8192cu.conf in directory /etc/modprobe.d/ with the command
```
sudo nano /etc/modprobe.d/8192cu.conf
```
and add the following lines
```
# Disable power management
options 8192cu rtw_power_mgnt=0 rtw_enusbss=0
```