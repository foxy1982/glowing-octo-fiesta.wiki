The Arduino we have is an Arduino Nano clone using a CH340 chip which means an extra driver is needed to program it.

Install the Arduino IDE software from [here](https://www.arduino.cc/en/Main/Software)

Install the CH340 driver from [here](http://kig.re/2014/12/31/how-to-use-arduino-nano-mini-pro-with-CH340G-on-mac-osx-yosemite.html).  Make sure you have selected "Arduino Nano" in the Arduino type menu.  The Arduino software should now recognise the Nano. I had a couple of glitches getting it working, I had the uninstall/reinstall the drivers to fix it.  Might be worth investigating if we can install this on the Pi.


To connect to the LED strip:
* Red - 5V
* Black - GND
* Green - D6

Upload the code to the Arduino from [here](https://github.com/foxy1982/glowing-octo-fiesta/blob/master/spikes/simpleTest.ino)