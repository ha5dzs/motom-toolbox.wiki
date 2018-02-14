NDI uses some expressions are used interchangeably. Here is a small list of expressions used in the documentation,  and their meanings in human language. Note that these are NOT in alphabetical order, so use the page search function in the browser if you are looking for something in particular!

| Expression    | Description   |
| :-------------:| ------------- |
| Registration | ~ is the process of making two cameras work together in a common global coordinate system. |
| Alignment | ~ is the change of the location of the origin and orientation of the global coordinate system. |
| Raw data (or Centroid data) | These two are used simultaneously in the documentation. The sensors are being read out sequentially. Instead of giving an X-Y coordinate for the sensor location, the Optotrak returns a single number. The centroid a scalar and tells the number of sensor pixel the marker was the brightest at. **NOTE THAT THE MARKER CENTROIDS ARE NOT THE SAME AS RIGID BODY CENTROIDS!** In this documentation, I am using the term 'raw data', in order to avoid confusion. |
| Full raw data | in addition to the raw data, the Optotrak system can also returns additional data as well: how bright the marker is, how much the sensor gain is set to, for example. This can be useful in debugging the system. Most users will never need to worry about these things. |
| Rigid body | There is an [entire page dedicated to this](Rigid-bodies).|
| 3D data | X-Y-Z coordinates of a marker. [Read about data formats here](Naming-convention-and-data-formats).|
| 6D data | The data belonging to a rigid body. It consists of an X-Y-Z triplet, which is the location of the rigid body's centroid, and a roll-pitch-yaw triplet in radians, which determines the rigid body's orientation. **NOTE THAT THE RIGID BODY CENTROIDS ARE NOT THE SAME AS THE MARKER CENTROIDS!**|