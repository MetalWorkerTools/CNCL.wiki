I converted my HBM 300 DC mini lathe in 2015 to CNC for about 100 $ (without display). I also made some small changes. For each change there is a zip file containing information, pictures and drawings.
There are two changes to improve the rigidity (cross slide nut fixation and carriage saddle press boards play reduction). Both are easy to do and undo. The result are best described as wow. You should try it!  
I initially started threading using a stepper to drive the spindle (only during threading). To make threading available for more lathe owners, I have added spindle sync threading to GRBL [Arduino Uno version](https://github.com/MetalWorkerTools/grbl-L) [Arduino Mega version](https://github.com/MetalWorkerTools/grbl-L-Mega). For the synchronization I added 2 proximity switches at the back of the spindle, one for the index pulse and one for the 8 synchronization pulses. Using only 1 sensor for the index pulse is also possible. 

Files and documentation can be downloaded [Download]()  
The CAD designs can be opened by (free software) [LibreCAD](https://sourceforge.net/projects/librecad) or [ProgeCAD](http://www.progesoft.com/en/products/progecad-smart)  
The electronic designs by (free software) [Eagle](https://www.autodesk.com/products/eagle/free-download) or [Kicad](https://www.kicad.org/)  

The items marked ** are needed for CNC conversion  
The items marked *** are optional for CNC conversion (Stepper controlled threading, knurling, broaching)  

- [Extending the spindle back to prevent swarf entering the gearbox](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/SpindleSync)
- [Changing the cross slide nut fixation to increase rigidity](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Cross%20Slide%20Spindle%20Nut)
- [Changing the carriage saddle press boards to increase rigidity](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Carriage%20Saddle%20Press%20Board)
- [Adding carriage gear cover to prevent swarf entering the gears](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Carriage%20Gear%20Cover)  
- ** [Adding a stepper to the Z-axis (carriage)](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Stepper%20Mount%20Carriage), in 2020 upgraded to 1.26 Nm Nema23
- ** [Adding a stepper to the X-axis (cross slide)](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Stepper%20Mount%20Cross%20Slide) , planned to upgrade to 1.26 Nm Nema23
- *** [Adding a stepper to the C-axis (spindle)](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Stepper%20Mount%20Spindle)
- ** [Connection the steppers to TB6600 drivers](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Connecting%20Steppers%20to%20drivers)
- ** [Connecting the TB6600 drivers to the GRBL controller (Arduino)](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Connecting%20Drivers%20To%20GRBL%20controller)
- [Cooling the TB6600 drivers](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Cooling%20the%20TB6600%20drivers)
- [Adding wireless communication to the GRBL controller](https://github.com/MetalWorkerTools/ESP8266Station/wiki)
- [Selecting a power supply](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Selecting%20a%20Power%20Supply)
- ["Quick change" tool holder](https://github.com/MetalWorkerTools/CNCL/tree/main/My%20Lathe/Quick%20Change%20Tool%20Post)
- [Adding proximity switches for spindle sync threading](https://github.com/MetalWorkerTools/CNCL/blob/main/My%20Lathe/SpindleSync/SpindleSync.pdf)
- [Adding Spindle RPM display](https://github.com/MetalWorkerTools/DC300_RPM_Display)
