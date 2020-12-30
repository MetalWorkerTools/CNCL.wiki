I converted my HBM 300 DC mini lathe in 2015 to CNC for about 100 $ (without display). I also made some small changes. For each change there is a zip file containing information, pictures and drawings.
There are two changes to improve the rigidity (cross slide nut and carriage saddle press boards). Both are easy to do and undo. The result are best described as wow. You should try it!  
I initially started threading using a stepper to drive the spindle (only during threading). To make things easy, I have added spindle sync threading to GRBL [Arduino Uno version](https://github.com/MetalWorkerTools/grbl-L) [Arduino Mega version](https://github.com/MetalWorkerTools/grbl-L-Mega). For the synchronization I added 2 proximity switches at the back of the spindle, one for the index pulse and one for the synchronization.  

Files and documentation can be downloaded [Download]()  
The CAD designs can be opened by (free software) [LibreCAD](https://sourceforge.net/projects/librecad) or [ProgeCAD](http://www.progesoft.com/en/products/progecad-smart)  
The electronic designs by (free software) [Eagle](https://www.autodesk.com/products/eagle/free-download) or [Kicad](https://www.kicad-pcb.org)  

The items marked * will be added soon  
The items marked ** are needed for CNC conversion  
The items marked *** are optional for CNC conversion (Stepper controlled threading, knurling, broaching)  

- Extending the spindle back to prevent swarf entering the gearbox
- Changing the cross slide nut fixation to increase rigidity
- Changing the carriage saddle press boards to increase rigidity
- Adding carriage gear cover to prevent swarf entering the gears
** - Adding a stepper to the Z-axis (carriage), in 2020 upgraded to 1.26 Nm Nema23
** - Adding a stepper to the X-axis (cross slide), planned to upgrade to 1.26 Nm Nema23
***- Adding a stepper to the C-axis (spindle)
** - Connection the steppers to TB6600 drivers
** - Connecting the TB6600 drivers to the GRBL controller (Arduino)
- Cooling the TB6600 drivers
- Adding wireless communication to the GRBL controller (ESP8266 station)
- Selecting a power supply
- Adding proximity switches for spindle sync threading
* - Making a "quick fix" tool holder
* - Making a collet holder ER32 & J7316A