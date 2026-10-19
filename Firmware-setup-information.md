Some firware needs a specific compiler setups to make the firmware more compatible with the original Grbl firmware. 
## GRBL-L  
No specific setup needed.  

## GRBL-L-Mega  
No specific setup needed. 

## uCNC  
In the configuration (use the web builder) you have to add the single axis homing module. For threading you have to add the G33 threading module.  

These settings are needed for compatibility reasons:  
#define DEFAULT_STATUS_MASK 7  
#define EMULATE_GRBL_STARTUP 3  
#define ENABLE_MULTI_STEP_HOMING  
#define ENABLE_LONG_HOMING_CYCLE  
#define ENABLE_GRBL_STYLE_HOMING  

These settings speedup the passes  
#define DELAY_ON_SPINDLE_SPEED_CHANGE 0  
#define DEFAULT_STATUS_MASK 7  

## FluidNC  
No specific setup needed.  

## grblHAL  
No specific setup needed.  
