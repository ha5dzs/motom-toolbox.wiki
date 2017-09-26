**You cannot calibrate the Optotrak system.**  
The calibration process is done in NDI's factory/workshop, and they make sure that the sensor units are as accurate as possible. Provided that you don't physically abuse your cameras or you won't subject them to extreme temperatures, they won't get mis-aligned. If you are way too curious for your own good and decided to look inside a camera and you meddled with an optical assembly, you will have to send it back to NDI. **The returned coordinates are always in millimetres**.  
What you can do is to **align** a coordinate system of a camera to your liking, and if you have many cameras looking at your experimental rig from many angles, you can **register** them together into a common coordinate system.  
Registration and aligmnent, irrespective of how many cameras you use, will need the following:
* A working Optotrak system
* A working [rigid body](Rigid-bodies)
* You being able to move and strategically place the rigid body accordingly.

## How does it work? 
You need to initialise your system with the standard camera parameters, and be able to record a couple of hundred frames of raw data to your disk. You will also need to load a rigid body to the system as well, as **the alignment is the process of assigning the rigid body's local coordinate system to the camera's global coordinate system**.
In the toolbox, this happens by calling `optotrak_align_coordinate_system()`, which is a [wrapper function](Convenience-scripts-and-wrapper-functions) of `nOptotrakAlignSystem()`. The freshly generated camera file contains the new camera parameters, and you will need to load it in your own experiment.  

If you use many cameras, you will have additional steps to do.
1. Initialise the system with the standard camera parameter file
2. Load the rigid body, and record raw data while you are moving the rigid body. Be sure that it stays visible to all cameras all the time
3. Generate the registered camera file with `optotrak_register_system_dynamic()`, which is a [wrapper function](Convenience-scripts-and-wrapper-functions) of `nOptotrakRegisterSystem()`.
4. Re-initialise the system, but this time, load the newly generated registered camera file, instead of the standard one.
5. Position your rigid body very carefully, where you want your coordinate system to align to
6. Record an other raw data with the rigid body that just sits there and visible to all cameras
7. Generate the new camera file using `optotrak_align_system()`
8. Save the newly generated camera file, which now holds the perfect registration and alignment to your desire.

# Implementation
The stand-alone scripts that are not included in the path by default are located in the `Alignment` directory.
From the toolbox, an implementation that detects your environment is available by calling `optotrak_align_my_system(config_file, rigid_body_file)`
Please follow the instructions on the command window. If you have to perform the registration process, which requires you stepping away from the monitor, the system will send you messages via the appearance of buttonless dialogue boxes. For example, like so:
```
As you have more than one camera, you will need to register them together. This requires the rigid body to be moved about in a volume.
There will be a countdown in a dialogue box. When this dialogue box disapppears, the recording begins. When the dialog box re-appears, the recording has finished.
Press Enter in the command window to continue.
>> 
```
It is also worth noting that the execution of this function will create the following files in the directory it is executed from:  
* `recording_used_for_alignment_yyyy-mm--dd_HH-MM.dat`
This file contains the raw data recording of the stationary rigid body, for the purpose of aligning the global coordinate system to the rigid body's local coordinate system. This is the recording that is used in `optotrak_align_coordinate_system()`