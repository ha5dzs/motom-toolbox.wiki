**You cannot calibrate the Optotrak system.**  
The calibration process is done in NDI's factory/workshop, and they make sure that the sensor units are as accurate as possible. Provided that you don't physically abuse your cameras or you won't subject them to extreme temperatures, they won't get mis-aligned. If you are way too curious for your own good and decided to look inside a camera and you meddled with an optical assembly, you will have to send it back to NDI. **The returned measurement units are in millimetres**.  
What you can do is to **align** a coordinate system of a camera to your liking, and if you have many cameras looking at your experimental rig from many angles, you can **register** them together into a common coordinate system.  
Registration and aligmnent, irrespective of how many cameras you use, will need the following:
* A working Optotrak system
* A working [rigid body](Rigid-bodies)
* You being able to move and strategically place the rigid body accordingly.

## How does it work? 
You need to initialise your system, and be able to record a couple of hundred frames of raw data to your disk. You will also need to load a rigid body to the system as well, as **the alignment is the process of assigning the rigid body's local coordinate system to the camera's global coordinate system**.
In the toolbox, this happens by calling optotrak_align_system(), which is a [wrapper function](Convenience-scripts-and-wrapper-functions) of nOptotrakAlignSystem(). The freshly generated camera file contains the new camera parameters, and you will need to load it in your own experiment.  

If you use many cameras, 