# Something failed. Now what?

If you are reading this, you probably got an error message and you are seconds away from giving up. This is OK, I have given up on projects too. But before you decide to close this page and go about your business, perhaps you could give it an other chance. I wrote this page based on feedback I got, and it may well help you too!

## `RUNME.m` fails when trying to compile. What can I do?
You should have some error message during the compilation process. If you got something like:
```
No supported C++ compiler found.
```
it means that the software couldn't compile the C-code because it doesn't know how to handle your C-compiler.
During development, six different compilers were used, five of which proved usable. These are:

* Microsoft Visual C++ 2015 Professional
* Microsoft Visual C++ 2015
* MinGW64 Compiler with Windows 10 SDK or later (C++)
* Microsoft Visual C++ 2017
* g++

You could try installing one of the Microsoft ones, or you may have something else installed. If you have a really old set-up, you could try Borland's Turbo C++, and Matlab R2008a.

First of all, type in this command, and see if your Matlab can see a compiler:
```
>> mex -setup C++
```
On a Mac (where the MOTOM toolbox doesn't work!) I am getting something similar to this:
```
>> mex -setup C++
MEX configured to use 'Xcode Clang++' for C++ language compilation.
Warning: The MATLAB C and Fortran API has changed to support MATLAB
	 variables with more than 2^32-1 elements. You will be required
	 to update your code to utilize the new API.
	 You can find more information about this at:
	 http://www.mathworks.com/help/matlab/matlab_external/upgrading-mex-files-to-use-64-bit-api.html.
>> 
```
The supported compilers in the MOTOM toolbox are listed in `compilers.m`. If the C-compiler you have does not appear in `compilers.m`, please add it yourself, and submit a bug report.

### How to add your own C-compiler?

