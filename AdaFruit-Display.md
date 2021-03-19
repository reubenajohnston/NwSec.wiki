# Adafruit 5" display backpack
The Adafruit 5" display backpack works well with the RPI-4B.  Here are some configuration tips.
NOOBS/Lakka/Raspbian all use the same settings for boot (see [here](http://www.raspberrypi.org/documentation/configuration/config-txt.md))
* NOOBS: In Raspbian, mount partition mmcblk0p1 and create a file config.txt in it that contains the lines below
* Lakka: In Raspbian, edit the file /media/pi/System/config.txt and add the lines below
* Raspbian: Edit the file /boot/config.txt and add the lines below (see docs (here)[https://www.raspberrypi.org/documentation/configuration/config-txt/])
<pre><code>
hdmi_group:0=2
hdmi_mode:0=87
hdmi_cvt:0=800 480 60 6 0 0 0
hdmi_drive:0=1
</code></pre>
* uncomment these lines in /boot/config.txt
<pre><code>
framebuffer_width=1280
framebuffer_height=720
</code></pre>

# Useful websites
* Adafruit [website](https://www.adafruit.com/product/2232) for product
    * [Configuration](https://learn.adafruit.com/adafruit-5-800x480-tft-hdmi-monitor-touchscreen-backpack/raspberry-pi-config)
* A design for a desktop stand is [here](https://www.thingiverse.com/thing:1335430)
    * Fabricate it using [treatstock](https://www.treatstock.com)
* Thin HDMI cables are highly recommended.  This one on [Amazon](https://www.amazon.com/Nanosecond-Super-Extreme-Speed-Cable/dp/B00LEELPTG) is excellent.