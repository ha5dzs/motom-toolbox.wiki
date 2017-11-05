> Disclaimer: This page is by far no substitute for any of the documentation released by Northern Digital. It touches the internal workings of the system superficially at best, and therefore the information presented here is not guaranteed to be accurate.  
**Do not _exclusively_ rely on this documentation, and proceed at your own risk.** 

# This is the online documentation for Zoltan's Optotrak toolbox

This toolbox allows you to initialise, configure and capture data using Northern Digital's Optotrak system, directly from Matlab. It has all the [documented API functions](API-functions-in-Matlab) accessible, but [not all functions work properly](Theory-of-operation), so I wrote [convenience scripts and extra C functions](Convenience-scripts-and-wrapper-functions) to help with hardware and data handling. 

## Where do I start?

If you are a total newcomer to the Optotrak system, you can start by reading [what it is and how it works](About-the-optotrak-system), and then perhaps you could continue with the official documentation. Afterwards, you can read the API documentation, to see how different functions are implemented. Then, [setting up the toolbox](Step-by-step-set-up-guide) will be much easier.
Of course, if you are not the RTFM type, you can head [straight to the examples](Examples-and-recommended-practice) which will give a fair idea on how the toolbox works.
You probably also want to [calibrate](Calibration) your system so you can work in your own coordinate system and/or you use many position sensors in your set-up.




