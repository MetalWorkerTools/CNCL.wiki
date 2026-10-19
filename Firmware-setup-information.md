Some firmware needs a specific compiler setup to make the firmware more compatible with the original Grbl firmware. For most compilers the is a lot of information on how to setup and compile the firmware. I could not find information on how to setup and compile uCNC. So next month I will make a YouTube video showing how to setup and compile uCNC using the uCNC web config.   
There is more compatible firmware but testing them all is not feasible.  

## GRBL  
No specific setup needed. Read the [WiKi](https://github.com/gnea/grbl/wiki) for more information.   

## GRBL-L  
No specific setup needed. Read the [WiKi](https://github.com/MetalWorkerTools/grbl-L) for more information.  

## GRBL-L-Mega  
No specific setup needed. Read the [WiKi](https://github.com/MetalWorkerTools/grbl-L-Mega) for more information.  

## uCNC  
I will make a video showing how to setup and use the uCNC web config next month. Read the [WiKi](https://github.com/Paciente8159/uCNC/wiki)   for more information.  

In the configuration (use the uCNC web builder) you have to add the single axis homing module. For threading you have to add the G33 threading module.  

These settings are needed for compatibility reasons. You need to add these lines to the _Custom Hal configs_ section in the WebConfig.  
#define DEFAULT_STATUS_MASK 7  
#define EMULATE_GRBL_STARTUP 3  
#define ENABLE_MULTI_STEP_HOMING  
#define ENABLE_LONG_HOMING_CYCLE  
#define ENABLE_GRBL_STYLE_HOMING  
#define DEFAULT_STATUS_MASK 7

These setting can speedup the passes, add them when appropriate.    
#define DELAY_ON_SPINDLE_SPEED_CHANGE 0  
  
## FluidNC  
No specific setup needed. Read the [WiKi](http://wiki.fluidnc.com/en/home) for more information. 

## grblESP32  
No specific setup needed. Read the [WiKi](https://github.com/bdring/Grbl_Esp32/wiki) for more information.   

## grblHAL
No specific setup needed. Read the [WiKi](https://github.com/grblHAL) for more information.  
