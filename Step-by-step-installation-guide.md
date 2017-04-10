# 1. Obtain Matlab, and install Microsoft Visual Studio Community with C++ support
Matlab needs a [supported C++ compiler](https://www.mathworks.com/support/compilers.html).
# 2. Obtain the Optotrak API from Northern Digital
You'll need to purchase this separately. This includes a manual, and about 40 example codes, pre-compiled.
# 3. Copy the copy the library files to their respective locations
When you install the API, the necessary files will be copied to your hard drive. The default installation path is on Windows:
```
C:\ndioapi\x86\oapi.dll -> <toolboxpath>/bin
C:\ndioapi\x86\oapi.lib -> <toolboxpath>/bin
C:\ndioapi\x64\oapi64.dll -> <toolboxpath>/bin
C:\ndioapi\x64\oapi64.lib -> <toolboxpath>/bin

C:\ndioapi\ndopto.h ->