# Recommended practice
The way you will use the Optotrak system is going to be different from how I use it in the lab. However, during the initialisation and data management, there are a few things that are perhaps less error-prone than others.
## When configuring data acquisition use the config files
The config files are written in the standard .ini syntax, and allows to manually adjust practically every key aspect on how the Otpotrak system gathers data. If you make a mistake, the `OptotrakSetupCollectionFromFile()` function will fail, and if you use the `optotrak_tell_me_what_went_wrong()` function, you most probably won't have to check `opto,err` at all.
Of course, you can initialise with `OptotrakSetProcessingFlags()` and `OptotrakSetupCollection()`, but it's your choice. I have included a few config files in the `example_config_files` directory.
## When accessing real-time data, watch for the sampling frequencies
If you want to immediately visualise the position data, you should include `DataGetLatest3D_as_array()` or `DataGetNext3D_as_array()` in your render loop. I have included [some functions](Data-visualisation) to plot some data, but don't use them for real-time visualisation, as they are slow by nature. The Optotrak system usually can work faster than the video rendering, so you can just fetch coordinates with `DataGetLatest3D_as_array()` every now and then.

# Examples
### `example_simple_experiment/example_simple_experiment.m`
This script configures the Optotrak system to stream data, and the trials are recorded in a 3D array, and stored in the memory. Probably this is the simplest way to use the system, and can be viable for small experiments. However, note that every trial is stored in the memory, and you will lose this information when the system crashes.

### `example_fileio_experiment/example_fileio_experiment.m`
This script uses data buffering. Every trial gets recorded using the data buffer functions, and every trial is saved as a separate raw data file in the `data` directory. Then, after re-initialising the system, the raw data files are loaded back, to calculate the 3D positions recorded in each trial.