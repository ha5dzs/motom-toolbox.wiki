# Recommended practice
The way you will use the Optotrak system is going to be different from how I use it in the lab. However, during the initialisation and data management, there are a few things that are perhaps less error-prone than others.
## When configuring data acquisition use the config files
The config files are written in the standard .ini syntax, and allows to manually adjust practically every key aspect on how the Otpotrak system gathers data. If you make a mistake, the `OptotrakSetupCollectionFromFile()` function will fail, and if you use `optotrak_tell_me_what_went_wrong()` function, you most probably won't have to check `opto,err` at all.
Of course, you can initialise with `OptotrakSetProcessingFlags()` and `OptotrakSetupCollection()`, but it's your choice. I have included a few config files in the `example_config_files` directory.
## When accessing real-time data, watch for the sampling frequencies
If you want to immediately visualise the position data, you should include `DataGetLatest3D_as_array()` or `DataGetNext3D_as_array()` in your render loop. I have included If possible, match the frame rate of the Optotrak system to the frame rate of your rendering. The Optotrak system usually can work faster than the video rendering. So, if this is the case, use `DataGetNext3D()_as_array`, if not, use `DataGetLatest3D_as_array()`.

# Examples
## `example_simple_experiment.m`
This script configures the Optotr