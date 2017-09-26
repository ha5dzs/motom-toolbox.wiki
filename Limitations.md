Here are some things that don't work properly with this toolbox:

***

# Non-blocking mode doesn't work
Non-blocking mode is when you use (`Request<datatype>() -> DataIsReady() -> Receive<data_type>`) to get your data.
For some reason, on 64-bit Windows, repeatedly calling `DataIsReady()` corrupts communication between the host computer and the SCU. Not sure why this happens, but I managed to replicate it in both C and Matlab, so I suspect it might be a bug in the API.
For accessing real-time data, this is not really an issue, just read data out repeatedly in your main experimental loop, and you have data without problems.
For spooling buffered data, this means that the function will be busy for the entire data collection time. There are two solutions to this:
* Call `DataBufferSpoolData()` as a separate thread, for example as a [batch job](http://www.mathworks.com/help/distcomp/batch.html) if you have the parallel toolbox:
```
parpool local;
batch_job_object = batch('optotrak_collector_script');
```
* Use `DataBufferStart()` and `optotrak_stop_buffering_and_write_out()`. These two functions lets you collect real time data in the background, while you are free to do anything else in your main thread. As a bonus, you still have access to the real-time data.


***

# ODAU functions are not implemented
The ODAU functions are not an immediate priority. I think you'll have to write wrapper functions in C as well, because the ODAU data is also organised in structure arrays.

***

# Rigid body transforms are only working with Euler-angles
The use of Euler angles is the most logical approach: it has a translation (X-Y-Z) and rotation (Roll-Pitch-Yaw, in radians) return array. This is what is used in computer graphics and in games. I just didn't implement the rest.

***

# No raw (centroid) or full raw (centroid + status) data available in Matlab
The wrapper functions I wrote have access to the raw data, and they are set to do the conversion on the host computer. Most Matlab users won't need this feature. NDI's conversion algorithms are very accurate and robust. If you want to develop your own algorithm to calculate positions from the raw data, you can expand this toolbox with your centroid conversion script.

***

# Only raw data is stored in the NDI floating-point files when buffering data to the hard drive
Storing raw data is very convenient, as it allows the extraction of coordinates as well as rigid body transforms. Also, should you decide to re-calibrate your system, you can do the conversion with the updated camera files or rigid body definitions.
***
# Raw data file conversion only works when the system is connected and properly initialised
As far as I can tell, `FileConvert()` only works when the camera file is loaded and the number of markers are previously defined. You can do this with `OptotrakSetupCollection()` or `OptotrakSetupCollectionFromFile()`, but that only works when you previously executed `TransputerInitializeSystem()` which requires `TransputerLoadSystem()`, which requires `TransputerDetermineSystemCfg()` to be called and be successful. However, `TransputerDetermineSystemCfg()` will fail if it doesn't detect an SCU and a camera. I haven't found a workaround to this.

***
# Registration only works with a moving rigid body
That function that is responsible to handle the camera registration using raw data recording of a static rigid body, `nOptotrakCalibrigSystem()` always fails. I don't know why.