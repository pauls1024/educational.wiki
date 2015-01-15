I have 2 different HDMI to VGA adapters.  One of them just works... the other requires me to make a couple of changes to /boot/config.txt.  Both adpaters work fine if I make the changes to config.txt.

I have Dell monitors with optimum resolution of 1280x1024@60Hz... the following code is inserted at the top of the default config.txt to make it all work.


```
# Settings for VGA monitor
# 1280x1024 60Hz.
# ref http://elinux.org/RPiconfig
# ref http://www.amazon.co.uk/gp/product/B007KEIRNG?psc=1&redirect=true&ref_=oh_aui_detailpage_o08_s00
# Force HDMI signal even if monitor not detected
hdmi_drive=2
hdmi_group=2
hdmi_mode=35
hdmi_force_hotplug=1
disable_overscan=0
```