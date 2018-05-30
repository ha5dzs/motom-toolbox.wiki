NDI uses some expressions are used interchangeably. Here is a small list of expressions used in the documentation,  and their meanings in human language. Note that these are NOT in alphabetical order, so use the page search function in the browser if you are looking for something in particular!

| Expression           | Description   |
| :-------------------:| ------------- |
| Registration | ~ is the process of making two cameras work together in a common global coordinate system. |
| Alignment | ~ is the change of the location of the origin and orientation of the global coordinate system. |
| Raw data (or Centroid data) | These two are used simultaneously in the documentation. The sensors are being read out sequentially. Instead of giving an X-Y coordinate for the sensor location, the Optotrak returns a single number. The centroid a scalar and tells the number of sensor pixel the marker was the brightest at. **NOTE THAT THE MARKER CENTROIDS ARE NOT THE SAME AS RIGID BODY CENTROIDS!** In this documentation, I am using the term 'raw data', in order to avoid confusion. |
| Full raw data | in addition to the raw data, the Optotrak system can also returns additional data as well: how bright the marker is, how much the sensor gain is set to, for example. This can be useful in debugging the system. Most users will never need to worry about these things. |
| Rigid body | There is an [entire page dedicated to this](Rigid-bodies).|
| 3D data | X-Y-Z coordinates of a marker. [Read about data formats here](Naming-convention-and-data-formats).|
| 6D data | The data belonging to a rigid body. It consists of an X-Y-Z triplet, which is the location of the rigid body's centroid, and a roll-pitch-yaw triplet in radians, which determines the rigid body's orientation. **NOTE THAT THE RIGID BODY CENTROIDS ARE NOT THE SAME AS THE MARKER CENTROIDS!**|
| SCU | System Control Unit. This is the 'heart' of the Optotrak system. |
| Strober | The markers are connected to this, and it makes sure they are being flashed accordingly. There are two types: **Marker strober**s have the RJ-10 4-pin connectors for the markers. **Tool strober**s can have other devices connected to, such as pre-made rigid bodies, and digitizing probes. For the DIY types, NDI sells tool strober development boards. |
| Marker | NDI's custom-fabricated infrared LED. The Optotrak Certus system uses 950 nm wavelength, and the GaAsAl chips are mounted on a round-shape copper/gold plated substrate to help with heat dissipation. The tops of the LEDs are covered in transparent resin. There are two sizes, 7 mm and 4 mm in diameter. |
| 'config file' | In this documentation, ~ is the data acquisition setting file. [Read about them here](What's-in-the-config-file%3F).|
| 'rigid body file' | This stores the the marker positions for a rigid body definition. [Read more about rigid bodies here](Rigid-bodies).|
| 'camera file' | These files store information about how the global coordinate system is aligned. The file size depends on how many cameras you are using in your set-up. The factory-set alignment is always 'standard.cam', which is being generated every time the system is initialized. |
| 'flags' | ~ are status information bits. They are used in many applications, and the toolbox has [some scripts](Convenience-scripts-and-wrapper-functions) to decode them to human-readable form. |
| rigid body transform | ~ is the process of calculating a [rigid body's](Rigid-bodies) location coordinates and orientation angles from its marker position data.|
| Position sensor | This term is used in the Optotrak Certus user guide to describe the camera.|
| Camera | The camera is the big aluminium assembly with the three black windows on it. It's very difficult to confuse it with anything else! :) |
| Sensor | One of the three imaging devices within a camera.|