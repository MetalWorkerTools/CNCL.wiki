Some firware needs a specific compiler setup to make the firmware more compatible with the original Grbl firmware. I will make a video showing how to use the uCNC web config.  

## GRBL-L  
No specific setup needed.  

## GRBL-L-Mega  
No specific setup needed. 

## [uCNC](https://github.com/Paciente8159/uCNC)  
I will make a video showing how to use the uCNC web config.  

In the configuration (use the web builder) you have to add the single axis homing module. For threading you have to add the G33 threading module.  

These settings are needed for compatibility reasons. You need to add these lines to the Custom Hal configs section in the WebConfig.  
#define DEFAULT_STATUS_MASK 7  
#define EMULATE_GRBL_STARTUP 3  
#define ENABLE_MULTI_STEP_HOMING  
#define ENABLE_LONG_HOMING_CYCLE  
#define ENABLE_GRBL_STYLE_HOMING  

These settings speedup the passes, add them when appropiate.    
#define DELAY_ON_SPINDLE_SPEED_CHANGE 0  
#define DEFAULT_STATUS_MASK 7  

## FluidNC  
No specific setup needed.  

## grblHAL  
No specific setup needed.  
