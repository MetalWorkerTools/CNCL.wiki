updated for upcoming CNCL release that supports 32 bit boards uCNC and FluidNC
 Firmware | Version | Threading | Test | Board | Interface   
 :--- | :--- | :--- | :--- | :---  | :--- 
uCNC | V1.17.1 | Y | F | Raspberry RP2040 | Wc 
uCNC | V1.17.2 | Y | F | STM STM32F103 | Wc 
uCNC | V1.17.1 | Y | F | Atmel SAMD21 | Wc 
uCNC | V1.16.6 | Y | F | Espressif ESP32 | W 
uCNC | V1.17.2 | Y | F | Arduino Mega 2560 R3 | Wc
GRBL-L | V1.3 | Y | F | Arduino Uno R3 | U
GRBL-L | V1.3 | Y | F | Arduino Uno R3 + ESP8266 | W
GRBL-L | V1.3 | Y | F | Arduino Uno R3 + HC05, HC04, SPP-C | Bt
GRBL-L | V1.3 | Y | F | Arduino Uno R3 Wi-Fi R3 RobotDyn | U,Wc
GRBL-L-Mega | V1.3 | Y | F | Arduino Mega 2560 R3  | U
GRBL-L-Mega | V1.3 | Y | B | Arduino Mega 2560 R3 + RAMPS 1.6 shield | U
GRBL-L-Mega | V1.3 | Y | F | Arduino Mega 2560 Wi-Fi R3 RobotDyn | U,Wc
GRBL | V1.1h |  N |  F | Arduino Uno R3 | U  
GRBL | V1.1h | N | F | Arduino Uno R3 + ESP8266 | W,1
GRBL | V1.1h | N | F | Arduino Uno R3 + HC04, HC05, SPP-C | Bt
GRBL | V1.1h | N | F | Arduino Uno R3 Wi-Fi R3 RobotDyn | U,Wc
GRBL-Mega | V1.1F | N | F | Arduino Mega 2560 R3 | U,1
Grbl_ESP32 | 1.3a | N | F | ESP32 WROOM devkit V01 | U,W,Bt
FluidNC | v4.0.1 | N | F | ESP32 WROOM devkit V01 | W
grbl-HAL |  | N | B | ESP32 WROOM devkit V01 | U
grbl-HAL |  | N | B | STM32F103C8T6 blue pill | U

F=Fully tested	B=Bench tested  
U=USB	W=WiFi
Wc=Wifi using serial to WiFi converter 
Bt=Bluetooth using serial to Bluetooth converter

Seems the latest unbranded Chinese Arduino Mega 2560 Wi-Fi R3 boards have an unreliable WiFi. I now use an external ESP8266 based WiFi board.