# 1. Obtain Matlab, and install Microsoft Visual Studio Community with C++ support
Matlab needs a [supported C++ compiler](https://www.mathworks.com/support/compilers.html). Check if you have it installed properly by typing:
```
>> mex -setup C++
```
in Matlab. you should see your installed compiler there. If you have more than one, select Microsoft's Visual C++. Linux users should use gcc.
# 2. Install NDI's Optotrak system as you would normally, and obtain the Optotrak API from Northern Digital
You'll need to purchase the API separately. **Make sure you use the latest version of Optotrak API. Versions prior to 3.14 most likely will not work!** This includes a manual, and about 40 example source code files, and their compiled binaries.
# 3. Copy the library files to their respective locations
When you install the API, the necessary files will be copied to your hard drive. If you use Windows, and chose to keep the default installation path, then copy the files to the directory of where you chose to save the toolbox to:
```
C:\ndioapi\oapi\dll\x86\oapi.dll   -> <toolboxpath>/bin/oapi.dll
C:\ndioapi\oapi\lib\x86\oapi.lib   -> <toolboxpath>/bin/oapi.lib
C:\ndioapi\oapi\dll\x64\oapi64.dll -> <toolboxpath>/bin/oapi64.dll
C:\ndioapi\oapi\lib\x64\oapi64.lib -> <toolboxpath>/bin/oapi64.lib

C:\ndioapi\ndlib\include\ndopto.h  -> <toolboxpath>/source/ndopto.h
C:\ndioapi\ndlib\include\ndtypes.h -> <toolboxpath>/source/ndtypes.h
C:\ndioapi\ndlib\include\ndhost.h  -> <toolboxpath>/source/ndhost.h
C:\ndioapi\ndlib\include\ndpack.h  -> <toolboxpath>/source/ndpack.h
```
# 4. Edit the header files
Since the library is NDI's intellectual property, I can't add the modified files here. Here is how to alter your header files so it will work with the toolbox:  
The Optorak API documentation specifically says do not do this, because they expect you to be able to set up your environment variables and compiler in such a way that these files will be in the include path. Since you are working with your own copies in the file that is native to the toolbox, you will not interfere with other software that uses the same API files, should you have any. In Matlab, by far is the easiest to edit the header files, and indicate that all the header files are in the same directory.

The simplest way to do this is with Matlab's editor is with the 'Find and Replace' function, in all the header files:
* Replace all instances of `#include <ndtypes.h>` with `#include "ndtypes.h"`
* Replace all instances of `#include <ndpack.h>` with `#include "ndpack.h"`
* Replace all instances of `#include <ndhost.h>` with `#include "ndhost.h"`  


This makes sure that the compiler uses the local copies.  

Also, additionally, copy and paste the following lines to the top of `ndopto.h`:
```
#include "ndtypes.h"
#include "ndpack.h"
#include "ndhost.h"
```
This way, you made sure that all four header files are properly used, and now you prepared your environment for using the toolbox!

# 5. Run `RUNME.m`
This script detects your environment, checks for compilers, generates all the required binary files from the API library, compiles the additional C files, and adds itself to the path. If there is something missing, it will give you meaningful error messages and gives you a hint on how to solve the problem it is facing.
You only need to use this script once.

# 6. Look at the examples and make your own code
Look at some [examples](Examples-and-recommended-practice). I have included examples that use real-time data, buffered data, the handling of rigid bodies, and virtual markers.