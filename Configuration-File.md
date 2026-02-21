The hd_config.ini file has a number of settings that can be configured to your liking. Below is an explanation of each setting and what it does.

### Enable1080iSupport
Can be set to true or false to enable or disable 1080i support. This allows you to keep 1080i video mode enabled on the console and have the patch ignore this video mode. When set to false 1080i will always be ignored regardless of the video settings set on the console, and the next highest resolution enabled will be used instead.

### Enable720pSupport
Can be set to true or false to enable or disable 720p support. This allows you to keep 720p video mode enabled on the console and have the patch ignore this video mode. When set to false 720p will always be ignored regardless of the video settings set on the console, and the next highest resolution enabled will be used instead.

### DisableAnamorphicScaling
Can be set to true or false, when set to true disables the anamorphic scaling effect that is applied when the widescreen video setting is enabled on the console. Anamorphic scaling will cause the video output to appear "compressed" or "squished" horizontally. It's recommended to leave this enabled to disable the effect.

<img width="717" height="960" alt="anamorphic_scaling" src="https://github.com/user-attachments/assets/2fd8404c-3832-4e18-b0f3-e424d4a9b8c1" />


### DisableAtmosphericFog
Can be set to true or false. When set to true atmospheric fog will not be rendered and may provide a slight increase to FPS. This will affect the visual appearance of things like water and ambient fog.

### FieldOfView
Floating point number that sets the horizontal field of view for the game camera. The default field of view is 70 degrees.

### SplitScreenFavor
Integer value that determines how the screen is divided when playing in split screen mode (multiplayer or single player). Possible values are 1 for horizontal split or 2 for vertical split (default).

### DisableHud
Can be set to true or false to change whether the player HUD is displayed or not. Setting to true will disable the player HUD.

### DebugMode
Can be set to true or false to enable or disable on screen debug output for FPS counter and GPU clock speed.

<img width="1280" height="720" alt="debug_mode" src="https://github.com/user-attachments/assets/800a62ce-d908-4976-8af1-fa81bcfc008b" />

### SetHddSpeed
Can be set to true or false to enable changing the HDD transfer speed. Changing the HDD transfer speed will improve loading times and help reduce texture and geometry pop-in issues in-game. This setting can be used on any BIOS image and is primarily for people who aren't running a BIOS image that increases the HDD transfer speed.

### HddSpeed
Integer value that controls the HDD transfer speed, valid values are 0 - 5. This setting is only used when **SetHddSpeed** is set to true and controls the UDMA transfer speed of the HDD. **In order to use UDMA 4 or 5 you must have an 80-wire IDE cable**. The stock 40-wire cable (or any aftermarket 40-wire IDE cable) will not be capable of transfer speeds at UDMA 4 or higher, and will result in the game failing to read data and crashing. If **HddSpeed** is set to a value that exceeds the maximum transfer speed of your HDD it will be capped to the the highest transfer speed your HDD supports.

### OverclockGPU
Can be set to true or false to enable or disable (default) GPU overclocking. Overclocking your GPU can result in system instability or permanent damage if you do not
understand the risks. Please read the following information carefully in order to prevent
permanent damage to your console. The GPU overclocking options have been set with default values
that are deemed reasonable for most xbox consoles. You should be able to change **OverclockGPU** to 
true and leave the other values alone and get decent results on any console. Only change these values if
you read and understand all the information provided. If you do not understand something
then you should not change these settings from the default values.

There's really no reason to overclock the GPU if you're only running the game at 480p. If you have
a RAM upgrade and want to run the game at 720p I recommend overclocking the GPU using the default
settings at the very least. For the best experience you'll want to fine tune the overclocking settings,
but please read and make sure you understand all of the risks associated with overclocking before proceeding.

When overclocking the GPU it will produce significantly more heat and failure to keep it
cool can result in the GPU cooking itself to death. If this happens the GPU will suffer
permanent damage and your Xbox motherboard will be toast. Please take the following precautions
when enabling overclocking:

1. Ensure the thermal paste on the GPU (and preferably CPU as well) has been replaced
  with new thermal paste. The console is over 20 years old, that factory thermal paste
  has turned to dust a long time ago.

2. If possible attach a small fan to the GPU heatsink, look at the 1.0 revision Xbox
  motherboards to see what this looks like. You can also just use the heatsink/fan from a
  1.0 console as well.

3. If possible attach a temperature probe to the GPU heatsink and monitor the temperature
  while adjusting overclocking settings to ensure your cooling is adequate.<br>  
  Please keep in mind that **THE ORIGINAL XBOX DOES NOT HAVE A BUILT IN TEMPERATURE PROBE IN/ON THE GPU!!!!!**
  This means that the GPU temperature shown by ALL HOMEBREW APPLICATIONS IS INCORRECT!!!!!<br><br>
  The only way to get accurate GPU temperature is to attach a temperature probe yourself.

All values for setting the GPU clock and fan speed overrides have been set to reasonable defaults.
Before making additional changes read the documentation for those values to understand how they work.

By enabling GPU overclocking you acknowledge that you have read and understood the risks outlined above.
You also acknowledge that:

1. I am not responsible for any damage that may happen to your console as a result of overclocking
  the GPU. You are proceeding at your own risk.

2. Every GPU is unique in how much you can overclock it, some may overclock very high, others may hardly overclock 
  at all. The default values below are set such that *most* GPUs should run fine at these speeds.<br>  
  If the default values causes your console to crash or result in system instability you can consider your 
  GPU to be on the weaker end and I would recommend trying this patch on another box that hopefully 
  has a better GPU.<br><br>
  If you want a technical explanation of this "better or worse" phenomenon you can google "GPU binning".

3. Running the game at 1080i (1080p internally) is going to run poorly no matter how high your GPU
  can overclock. I only added support for it to see if I could get it to work and to take sweet screenshots.
  It's not intended to be used for actually playing the game, though you're free to try it and see for yourself.

4. Overclocking will only help so much. There will be times when the GPU isn't maxed and further overclocking
  doesn't cause the FPS to increase. The GPU simply wasn't meant to handle this much load and even
  with overclocking it only has so much processing power considering how many pixels it needs to
  draw when running in 720p+.

The v1.6 consoles are known to have better GPUs that can overclock higher than the earlier revision consoles. For the best experience I recommend enabling overclocking and fine tuning the overclocking values for your console. If your console fails to overclock to 300Mhz (**GPUClockStep** = 36) I would highly recommend finding another console that can hold a stable overclock at 300Mhz. Anything above 300Mhz is even better but may not provide a significant increase in performance.

### GPUClockStep
Integer value that controls the "step" value for how the GPU clock frequency is calculated. You can use the following
equation to calculate the expected clock frequency based on the step value:

      clock frequency = (step * 16.6667) / 2

A stock Xbox console will have a step value of 28 to give a clock frequency of 233 Mhz. The recommended
value of 32 (266 Mhz) has been chosen as a reasonable default that should work on most consoles. The highest
we've seen a GPU clock and be considered stable is upwards of 400Mhz and that is considered a "cream of the crop" GPU.
Others have failed to overclock passed 300Mhz and some will not even make it that high at all.

If you increase this value it's recommended you only add +1 and then let the console run for upwards 
of 20-30 minutes before making additional changes.

The best test is one that will put the most stress on the GPU, increasing this value and then idling at 
the main menu doesn't mean it's stable. 

### EnableFanSpeedOverride
If set to true the stock fan speed will be overridden using the fan speed value below. If you try to enable
GPU overclocking and disable the fan speed override the fans will be forced to max to protect your Xbox
from yourself, who clearly didn't read the warnings above. Fan speed override will only take effect if
GPU overclocking is enabled. If you don't want GPU overclocking but do want fan speed increased while playing
you should change the settings in your dashboard/BIOS instead.

### FanSpeedValue
Integer value from 10 to 100 that represents the speed the fans should be set to (in percent). Ex: 75 = 75% speed.
The default fan speed the console runs with is 10%.