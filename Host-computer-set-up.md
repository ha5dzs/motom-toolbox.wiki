# Setting up your host computer

Ideally, your environment is automatically set up during the installation process of NDI's software. However, additional settings and files might be required, if you have issues accessing the Optotrak system with the toolbox, but everything seems to work fine with First Principles.  
**A typical set-up would be something like this:**
- A recent version of Matlab (i.e. R2015b or newer)
- 64-bit Windows 10
- Latest OAPI and drivers
- USB connection between the host computer and the SCU

# Drivers and required `.dll` files
Besides installing the drives the Optotrak system came with, a number of steps may be required to use the system.  
In the `optotrak.ini` file, make sure that the drivers are correctly selected:
```
[OPTOTRAK System]
Driver   = usblink.dll
Driver64 = usblink64.dll
.
.
.
```
-or-
```
[OPTOTRAK System]
Driver   = etherlink.dll
Driver64 = etherlink64.dll
.
.
.
```
Make sure that the timeouts are sensible values (i.e. non-zero) values too. I use `ResetTimeout = 1500` and `PropagationTimeout = 5000` or so. Note that these delays are for the USB connection only. Also, make sure that the appropriate `.dll` file is copied to the `drivers` directory.
**When Ethernet is used, make sure that you use the IP address of the SCU**, otherwise you may have issues with hostname resolving. This also means that you should program your SCU with the RS-232 cable and the included software to suit your local network in the lab:
```
[Ethernet Options]
Server Address = 192.168.65.10
Control Port = 9999
Data Port = 10000
Data Timeout = 10000
Reset Delay = 10000
```
# Environment variables
By default, `$ND_DIR`, `$ND_USER_DIR`  should be pointing to where the Optotrak files are located (`C:\ndigital`), so if you want to change the default set-up, you need to edit these environment variables too.
Linux users should create these, as systems and distributions may be different.

# Permissions

Ideally you should have either admin privileges on Windows. At the very least your user should be able to have full access to the `settings`, `realtime` and `logs` directories.