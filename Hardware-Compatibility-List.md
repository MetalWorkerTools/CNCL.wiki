updated for upcoming CNCL release that supports 32 bit boards running uCNC, FluidNC and grblHAL
 Firmware | Version | Threading | Test | Prossessor | Board | Interface   
 :--- | :--- | :--- | :--- | :---  | :--- | :---  
uCNC | v1.17.1 | Y | F | Raspberry | RP2040 | We 
uCNC | v1.17.2 | Y | F | STM | STM32F103C8T6 blue pill | We 
uCNC | v1.16.6 | Y | F | Espressif | ESP32 WROOM devkit V01 | W  
uCNC | v1.17.1 | Y | F | Atmel | SAMD21 | We 
uCNC | v1.17.2 | Y | F | Atmel | Arduino Mega 2560 R3 | We
GRBL-L | v1.3 | Y | F | Atmel | Arduino Uno R3 | U, We, Bte
GRBL-L | v1.3 | Y | F | Atmel | Arduino Uno R3 Wi-Fi R3 RobotDyn | U,W
GRBL-L-Mega | v1.3 | Y | F | Atmel | Arduino Mega 2560 R3 | U
GRBL-L-Mega | v1.3 | Y | B | Atmel | Arduino Mega 2560 R3 + RAMPS 1.6 shield | U
GRBL-L-Mega | v1.3 | Y | F | Atmel | Arduino Mega 2560 Wi-Fi R3 RobotDyn | U,W
GRBL | v1.1h | N | F | Atmel | Arduino Uno R3 | U,We,Bte  
GRBL | v1.1h | N | F | Atmel | Arduino Uno R3 Wi-Fi R3 RobotDyn | U,W
GRBL-Mega | v1.1F | N | F | Atmel | Arduino Mega 2560 R3 | U
Grbl_ESP32 | v1.3a | N | F | Espressif | ESP32 WROOM devkit V01 | U,W,Bt
FluidNC | v4.0.1 | N | F | Espressif | ESP32 WROOM devkit V01 | W
grbl-HAL | 20261008 | N | B | Espressif | ESP32 WROOM devkit V01 | U
grbl-HAL | 20211103 | N | B | STM | STM32F103C8T6 blue pill | U

F=Full test on the lathe  
B=Bench tested  
U=USB  
W=WiFi (onboard)  
We=Wifi external serial to WiFi converter (ESP8266)  
Bt=Bluetooth (onboard)    
Bte=Bluetooth external serial to Bluetooth converter (HC04, HC05, SPP-C)  

Seems the latest unbranded Chinese Arduino Mega 2560 Wi-Fi R3 boards have an unreliable WiFi. I now use an external ESP8266 based WiFi board.