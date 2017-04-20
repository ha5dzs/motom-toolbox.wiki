# Recommended practice
The way you will use the Optotrak system is going to be different from how I use it in the lab. However, during the initialisation and data management, there are a few things that are perhaps less error-prone than others.
## When configuring data acquisition use the config files
The config files are written in the standard .ini syntax, and allows to manually adjust practically every key aspect on how the Otpotrak system gathers data. If you make a mistake, the `OptotrakSetupCollectionFromFile()` function will fail, and if you use `optotrak_tell_me_what_went_wrong()` function, you most probably won't have to check `opto,err` at all.
Of course, you can initialise with `OptotrakSetProcessingFlags()` and `OptotrakSetupCollection()`, but it's your choice. I have included a few config files in the code.
## When accessing real-time data, watch for the sampling frequencies
If you want to immediately visualise the position data (for example, body tracking in virtual reality), you should include `DataGetLatest3D_as_array()` or `DataGetNext3D()_as_array` in your render loop. If possible, match the frame rate of the Optotrak system to the frame rate of your rendering. The Optotrak system usually can work faster than the video rendering. So, if this is the case, use `DataGetNext3D()_as_array`, if not, use `DataGetLatest3D_as_array()`.
## When buffering data, start the data collection in a different thread.
If the Optotrak system is configured to collect buffered data, you will find that `<FUNCTION NAME HERE>` or `<FUNCTION NAME HERE>` will hold for the entire data acquisition (or, in NDI's terminology, 'collection') time. If you have the Parallel computing toolbox purchased with Matlab, you can start the data collection as a separate thread, like so:
```
parpool local; % Start the parallel pool, if not done already
batch_object = batch('data_collection_script');
```
...where `data_collection_script` is the one which has `<FUNCTION NAME HERE>` or `<FUNCTION NAME HERE>` included, and it also saves the data into a file. This way, while the Optotrak system is recording data, you can do other things in your code.
If you don't have the parallel computing toolbox, then you might be able to run run a second instance of Matlab, but it has a longer start-up delay:
```
system('matlab -nodisplay -nodesktop -r "run data_collection_script");
```
# Examples
## get_real_time_position3d.m
This script initialises the Optotrak system using the `standard` camera file. The data acquisition is configured using `stream_real_time_data_with_blocking.ini`. Then it executes OptotrakGetNodeInfo(), which reads the system settings, which correspond to the config file loaded earlier. Afterwards, the marker are being turned on by calling `OptotrakActivateMarkers()`, and the script collects 10 frames:
```
for(i=1:10)
    % Invisible markers will be NaN.
    [~, frames(i), positions(i, :), flags(i)] = DataGetNext3D_as_array; %You can use this in the render loop.
end
```
When this is completed, the markers are turned off by calling `OptotrakDeActivateMarkers()`, and the system is shut down gracefully with `optotrak_kill`.
## get_120089_cube_real_time_rigid_body_transform
The NDI part number 120089 is the infamous cube, and it has the legacy 3020-series connector. If you buy it, you will also need a 3020 converter with it, and you can use with the Certus system. This cube is also used in the multi-sensor calibration scripts.
Plug in the cube to the SCU's port 1, and execute the script.
This script initialises the Optotrak system using the `standard` camera file. The data acquisition is configured using `stream_real_time_data_with_blocking_120089_cube.ini`. Then it executes OptotrakGetNodeInfo(), which reads the system settings, which correspond to the config file loaded earlier. Afterwards, the marker are being turned on by calling `OptotrakActivateMarkers()`, and the script collects 10 frames:
```
for(i=1:10)
    % Invisible markers will be NaN.
    [~, frames(i), translation(i, :), rotation(i,:), positions(i, :), flags(i)] = DataGetNextTransforms2_as_array(markers); %You can use this script in the render loop.
end
```
When this is completed, the markers are turned off by calling `OptotrakDeActivateMarkers()`, and the system is shut down gracefully with `optotrak_kill`.
