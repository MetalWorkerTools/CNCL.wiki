Grbl controllers can be connected using USB, Bluetooth or WiFi.

## Grbl USB connection
The easiest way to connect the GRB controller to a computer (tablet) is using an USB connection. This is always a good starting point. Use the shortest cable possible and keep the USB cable away from the stepper cables. If the USB connection works fine, you could try to connect to Bluetooth or WiFi. 

## Grbl WiFi connection
WiFi is super fast and works very reliable in my 8m x 2m shop. For the WiFi connection I use an ESP8266 module (less then 3$ on eBay).  
There is also an Arduino (Uno and Mega) with an onboard ESP8266 module. This works really well and this is my preferred solution. It is supplied by [robotdyn](https://robotdyn.com/) and also available on eBay (search for UNO WiFi R3 ESP8266).  

## ESP8266 WiFi firmware
The ESP8266 module [firmware](https://github.com/MetalWorkerTools/CNCL/tree/main/Grbl%20Connections/ESP8266Station%20Firmware) needs to be flashed with [firmware](https://github.com/MetalWorkerTools/CNCL/tree/main/Grbl%20Connections/ESP8266Station%20Firmware). This can be done by using the Arduino IDE and a cheap USB to Serial adapter. 
I have made a small Arduino firmware program [ESP8266Station](https://github.com/MetalWorkerTools/CNCL/tree/main/Grbl%20Connections/ESP8266Station%20Firmware). This firmware supports MDNS and LLNMR so the WiFi module can be accessed by the HostName set in the program. Along with this program comes a small [manual](https://github.com/MetalWorkerTools/CNCL/blob/main/Grbl%20Connections/ESP8266Station.pdf) for flashing the [firmware](https://github.com/MetalWorkerTools/CNCL/tree/main/Grbl%20Connections/ESP8266Station%20Firmware) using the Arduino IDE.
 
## Configuring WiFi
The ESP8266Station firmware works in "Transparent Mode", It simply passes the data. Configuration is done by adjusting a few settings in the program before flashing. After flashing the firmware the module can be accessed by the HostName you set in the program. Read the [manual](https://github.com/MetalWorkerTools/CNCL/blob/main/Grbl%20Connections/ESP8266Station.pdf) for more information.

## USB to Serial adapter
To flash the firmware on a ESP8266 WiFi or CHxx bluetooth module, you need an USB to Serial adapter. I use a CP2102 or CH340 module that you can buy for less than 2$ on eBay. These modules come with a 3V3 power supply you can use to power the ESP8266 or HC-0X module for configuration (only). 
You can use 4 (Dupont) patch cables for the connection, but I also made a breakout board for the CP2101 module having an IDC6 (flat cable) connector that fits the breakout boards I made for the HC0X and ESP8266 modules. 


## Grbl Bluetooth connection
The serial port on the Arduino can be used to connect a Bluetooth module. I tried the cheap, less than 3$ on eBay, HC05, HC04 and the SPP-C modules. All work well but the HC-05 module is my favorite because its fast communication and easy to configuration. To connect the Bluetooth module to the Arduino you need a [level converter](https://github.com/MetalWorkerTools/CNCL/wiki/Grbl-connections#level-converters).  
The Bluetooth communication can be tested using a program like **BT-serial**.

## Configuring Bluetooth 
The Bluetooth modules needs to be configured (Baud rate). This can be done using the Arduino and a [Level converter](https://github.com/MetalWorkerTools/CNCL/wiki/Grbl-connections#level-converter-and-breakout-boards), but it is easier to use a USB to serial adapter and a terminal 
program like CoolTerm. 

## Level converter and breakout boards
The HC0X and ESP8266 modules accept max 3.3 volts inputs. A straight connection to the Arduino will destroy them. To connect these modules you need a level converter on the RX input of the modules. Because a mistake is done easy, I also use a level converter on the TX output of the modules. For easy connection I made [breakout boards](https://github.com/MetalWorkerTools/CNCL/tree/main/Grbl%20Connections) with level converters and an IDC6 (flat cable connector).   
If can not make your own boards, buy a level converter they are cheap (less then 1$ on eBay) and easy to use. Buy the BOB-12009 from SparkFun or look on eBay. 

## Arduino  Uno Shield 
For the Arduino I made a [Shield](https://github.com/MetalWorkerTools/CNCL/tree/main/Grbl%20Connections/ArduinoShield%20V01) for connecting the stepper drivers and added an IDC6 connector for connecting a wireless (Bluetooth or WiFi) module. 

## Boards and Schematics 
All [boards and Schematics](https://github.com/MetalWorkerTools/CNCL/tree/main/Grbl%20Connections) are included as Eagle files. 