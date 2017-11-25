# Linux HOWTO

Getting the MOTOM toolbox to work on Linux requires additional steps and is considerably more difficult than on Windows. At the time of writing, Matlab R2017b requires gcc 4.9 to bild `.mex` files. Downgrading the compiler to an earlier version on a recent Linux system can be problematic, as it also required downgrading all the dependent libraries, which will most certainly produce more dependency problems further down the line. The only Linux computer I had access to runs a recent version of Ubuntu. Since I am using the computer for compiling a number of other projects, I decided not to install this compiler, and that gives me linking errors when I am compiling `.mex` files.
**This means that I could not test the C wrapper functions on Linux at all, and that nothing is guaranteed to work!**  

gcc 4.9 is available directly [from the repositories of](https://packages.debian.org/jessie/gcc-4.9) [Debian Jessie](https://www.debian.org/releases/jessie/).

### Windows is **strongly** recommended to run the MOTOM toolbox. If Linux is required, install Debian Jessie.

## Steps to set up for a Debian-based system
0. **Install the software, and make sure you can communicate with the system.**  
Ethernet should be straightforward, only the IP address of the SCU needs to be added. **The default path for the software is** `/usr/NDIoapi/ndigital/*`  
If the USB interface is used, the kernel will most probably not load the `ftdi` module. It is required to have a specific `udev` rule to make sure the correct driver loads when the USB device is plugged in:
- Copy the included `ndi-udev.rules` to `/etc/udev/rules.d`
- Reload rules as root by: `# udevadm control --reload-rules`
- Edit `/usr/NDIoapi/ndigital/settings/optotrak.ini`, and change `etherlink.so` to `usblink.so` or `usblink.i386.so`, depending on your architecture. All the `.so` files have to be in `/usr/NDIopapi/ndigital`
- Check if the connection works by executing `$ ./usr/NDIoapi/ndigital/programs/optstetup`

1., In addition to the 