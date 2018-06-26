Getting the MOTOM toolbox to work on Linux requires additional steps and is considerably more difficult than on Windows. At the time of writing, Matlab R2017b requires gcc 4.9 to bild `.mex` files. Downgrading the compiler to an earlier version on a recent Linux system can be problematic, as it also required downgrading all the dependent libraries, which will most certainly produce more dependency problems further down the line. The only Linux computer I had access to runs a recent version of Ubuntu. Since I am using the computer for compiling a number of other projects, I decided not to install this compiler, and that gives me linking errors when I am compiling `.mex` files.
**This means that I could not test the C wrapper functions on Linux at all, and that nothing is guaranteed to work!**  

gcc 4.9 is available directly [from the repositories of](https://packages.debian.org/jessie/gcc-4.9) [Debian Jessie](https://www.debian.org/releases/jessie/).  
As of Matlab R2018a, gcc 6.3 is supported.

### Windows is **strongly** recommended to run the MOTOM toolbox. If Linux is required, install Debian Jessie.

## Steps to set up for a Debian-based system
### -1. Install the software, and make sure you can communicate with the system. 
Ethernet should be straightforward, only the IP address of the SCU needs to be added. **The default path for the software is** `/usr/NDIoapi/ndigital/*`  
If the USB interface is used, the kernel will most probably not load the `ftdi` module. It is required to have a specific `udev` rule to make sure the correct driver loads when the USB device is plugged in:
- Copy the included `ndi-udev.rules` to `/etc/udev/rules.d`
- Reload rules as root by: `# udevadm control --reload-rules`
- Edit `/usr/NDIoapi/ndigital/settings/optotrak.ini`, and change `etherlink.so` to `usblink.so` or `usblink.i386.so`, depending on your architecture. All the `.so` files have to be in `/usr/NDIoapi/ndigital`
- Check if the connection works by executing
```
$ ./usr/NDIoapi/ndigital/programs/optstetup
```


### 0. Make sure Matlab detects the C compiler
If you haven't already done so, install `gcc` by typing as root:
```
# apt-get install gcc-4.9
```
...or, if you are using Ubuntu, and Matlab R2018a or later:
```
# apt install gcc-6
```
In Matlab, type `>> mex -setup C++`. You should now see the C compiler, without any warnings.


### 1. Copy `liboapi.so` to `/bin` in the toolbox
Also, similarly to how it's done in Windows, copy all the other files to the relevant directories, i.e.:
```
.../oapi/dll/x86/oapi.dll   -> <toolboxpath>/bin/oapi.dll
.../oapi/dll/x86/oapi.lib   -> <toolboxpath>/bin/oapi.lib
.../oapi/dll/x64/oapi64.dll -> <toolboxpath>/bin/oapi64.dll
.../oapi/dll/x64/oapi64.lib -> <toolboxpath>/bin/oapi64.lib

.../ndlib/include/ndopto.h  -> <toolboxpath>/source/ndopto.h
.../ndlib/include/ndtypes.h -> <toolboxpath>/source/ndtypes.h
.../ndlib/include/ndhost.h  -> <toolboxpath>/source/ndhost.h
.../ndlib/include/ndpack.h  -> <toolboxpath>/source/ndpack.h
```
...while the `.dll` files are not needed in Linux, the script checks if they are in the correct place.

### 2. Edit the header files
Changing `#include <ndopto.h>` to `#incliue "ndopto.h"` will tell the compiler to use the local version here in the toolbox. Please don't do this with standard C header files, such as `<stdio.h>`, `<limits.h>`, or `<borfix.h>`. Also, additionally, copy and paste the following lines to the top of `ndopto.h`:
```
#include "ndtypes.h"
#include "ndpack.h"
#include "ndhost.h"
```
Furthermore, add the lines to the beginning of `ndhost.h`
```
/* Added define for Linux. */
#define PLATFORM_LINUX
```
### 3. Run `RUNME.m`

The shared library files will be built. As described above, I do not have a supported C compiler on Linux, so I am getting link errors when it compiles the C files.  
Assuming everything went well and everything was compiled, using the toolbox should now be platform-independent. The code that was written in the Windows version of Matlab should now work perfectly on Linux, and vice versa.