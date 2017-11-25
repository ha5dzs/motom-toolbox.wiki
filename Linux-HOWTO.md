# Linux HOWTO

Getting the MOTOM toolbox to work on Linux requires additional steps and is considerably more difficult than on Windows. At the time of writing, Matlab R2017b requires gcc 4.9 to bild `.mex` files. Downgrading the compiler to an earlier version on a recent Linux system can be problematic, as it also required downgrading all the dependent libraries, which will most certainly produce more dependency problems further down the line. The only Linux computer I had access to runs a recent version of Ubuntu. Since I am using the computer for compiling a number of other projects, I decided not to install this compiler, and that gives me linking errors when I am compiling `.mex` files.
**This means that I could not test the C wrapper functions on Linux at all, and that nothing is guaranteed to work!**  

gcc 4.9 is available directly [from the repositories of](https://packages.debian.org/jessie/gcc-4.9) [Debian Jessie](https://www.debian.org/releases/jessie/).

### Windows is **strongly** recommended to run the MOTOM toolbox. If Linux is required, install Debian Jessie.

## Steps to set up
1. Install the software, and make sure you can communicate with the system. Ethernet should be straightforward, only the IP address of the SCU needs to be added. **the default path for the software is** `/usr/NDIoapi/ndigital/*`  
If the USB interface is used, the kernel will most probably not load the `ftdi` module. It is reuired to have a specific `udev` rule to make sure the correct driver loads when the USB device is plugged in:  
