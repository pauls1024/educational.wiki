trying to set up a O2 data sim, using a huwaei 173 usb dongle on the raspberry Pi...
refs:

https://www.thefanclub.co.za/how-to/how-setup-usb-3g-modem-raspberry-pi-using-usbmodeswitch-and-wvdial

https://wiki.debian.org/Modem/3G


....update feb 2015:
struggled to get the Pi to connect with the dongle plugged in to the pi and with only GPRS (no 3G) in the area ... not sure why... 

currently connecting an M2M SIM to a cisco srp527W router using on demand connection.  The router brings up the dongle connection when the Pi wants to connect to the net.  Cron jobs on the pi bring up wifi and ping the internet just before another cron job sends data update as csv from the weather station .plot.ly.  Then another cron job brings down wifi 30 mins later, and then the SRP527 closes the mobile data connection 5 mins after that.
