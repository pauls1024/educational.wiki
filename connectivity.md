+ RJ45 Ethernet
+ [[USB WiFi]]
+ [[USB 3G]]
+ USB bluetooth
+ SPI serial
+ I2C 
+ usb console [[https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/overview]]
+ [[VGA adapter to hdmi port]]


Interesting idea to save lugging screens around ... the school has IPads.  Can I use VNC (tightvncserver) on the Raspberry Pi to transmit the screen to the IPad over wifi?
[[http://www.raspberrypi.org/forums/viewtopic.php?f=29&t=89284&sid=2be96b1b116a306efff3a480d604f585&start=25]]
  I think a usb keyboard and mouse would offer more control and be a better experience so vnc needs to share the local 5900 session I think. 

Turns out tightvncserver does not share the :0 working desktop ... if you want to use the ipad as a screen and still use a phyical usb keyboard and mouse then try x11vnc as the server on the Pi [[http://www.codeclinic.de/2014/01/raspberry-pi-setting-vnc-raspbian-pt2/]]

Eureka... using **x11vnc** on the Raspberry Pi and  **MochaVNC lite** on the ipad I can have a headless Raspberry Pi with a local usb keyboard and mouse, and use the ipad as a screen.  The cursor shows up on the Ipad when you configure "local mouse" off.  IDLE and Scratch seem to be quite usable, and local programs control the GPIO just fine ....
```
x11vnc -forever --usepw -display :0 -ultrafilexfer
```

and here is an interesting like describing using an android tablet as a Raspbian screen :[[http://blog.mohammedlakkadshaw.com/Android_as_display.html#.VKe5ziusXD4]]
use** pocketvnc** on android and **x11vnc** on the Pi server.
