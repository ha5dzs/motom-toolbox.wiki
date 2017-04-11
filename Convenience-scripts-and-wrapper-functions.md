There are certain things in the Optotrak system that can be automated, or in typical cases requires no manual interaction. I call these 'convenience scripts', which allows you to use your system quickly and painlessly with the use of the API functions in the toolbox.

# Convenience scripts
## `make_mrproper.m`
This script cleans build and temporary directories. As git [doesn't work conveniently with empty directories](https://www.google.co.uk/search?hl=en&q=git+empty+directory), this script adds placeholder files in the directories it just wiped. After the execution of this script, you have to re-compile everything. 
## `add_toolbox_to_path.m`
Sometimes I work on a shared computer, which means that I can't add the path permanently. You can run this script to add the relevant sub-directories to Matlab's path, allowing you to call these functions.
## `RUNME.m`
Ideally, this is the first script you run, [after setting up your environment](Step-by-step-set-up-guide) in a few steps.
## `load_optotrak_lib.m`
Once you compiled your files with `RUNME.m`, you won't have to do it again on the computer you are using. Execute this script to load the Optotrak library to Matlab, so you have access to all the API functions ([with these limitations](Theory-of-operation)).
## `optotrak_<foobar>_decoder.m`
These scripts decode the flags you recovered with the functions. Normally, in C, you have the `#define <foobar>` directives, but they get lost in the transition to Matlab. So, I made these functions, and they return a cell array with the names and meanings of the flags.
## `optotrak_startup.m`
This function does the optotrak reset dance, the following way:
* Checking whether the compiled binaries exist
* `TransputerDetermineSystemCfg()`
* `TransputerLoadSystem('system')`
* `TransputerInitializeSystem(2)`
It is working as a function, so it returns a zero if completed successfully. It also has the necessary delays and error management, so if it fails for some reason, you'll hopefully have an idea why.
## `optotrak_kill.m`
Use this script to get rid of any running Optotrak software, and to unload the libraries from the memory. These are the steps it does:
* `OptotrakDeActivateMarkers()`
* `OptotrakStopCollection()`
* `TransputerShutDownSystem()`
* After all these are completed, it unloads the Optotrak library.
Note: If you type `clear all` in Matlab after calling this script and it crashes, you may well have a memory leak.
