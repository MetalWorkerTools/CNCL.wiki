### Grbl connections
Connections to a grbl (compatible) controller can be made by USB, Bluetooth or Wifi.

## Grbl USB connection:

For connecting a PC or Tablet to the GRBL controller, USB is the first connection you should try. Keep the USB cable as short as possible and away from the stepper and supply cables. When the Tablet is charged using that same USB connector, you need an active hub to keep the tablet charged when using USB.
## Grbl Bluetooth connection:
The GRBL controller can be connected using a low cost Blue Tooth device. I used a HC05, HC04 and a CPPC module. The HC05 is the fastest but needs a button/jumper to get it in configuration (AT) mode. The HC04 is the slowest but is in configuration mode when not connected. The CPPC is the cheapest module.
All these modules need a 3V3 power supply and a 5V to 3V3 level converter on their input pins. To avoid damage when wired wrong, i use level converters on all pins. I included the eagle project for the level converter i made, but you can also buy them on ebay or from SparkFun. They are cheap and easy to use (BOB-12009 from SparkFun).

I prefer a WiFi connection because in my shop, it is fast, reliable, needs less cables, no ground loops and it is easy to realize. There are Arduino Uno and Mega boards having an onboard ESP8266 processor. 