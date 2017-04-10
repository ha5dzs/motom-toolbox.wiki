The toolbox uses a hybrid approach: Most functions are available through [Matlab's shared library](https://www.mathworks.com/help/matlab/using-c-shared-library-functions-in-matlab-.html) support, which allows the direct use of the functions described in the API. However, there are functions that don't work properly with this approach, and I wrote handler functions in C, and compile it during toolbox set-up.

During the execution of the RUNME.m script, Matlab searches for the available functions in the library and the header file, and pastes these functions together in its own binary file. Then, all needs to be done is to make sure that the library is loaded:
```
loadlibrary(<libname>, <prototypes.m>)
```
and then, the functions are made to be available in a wrapper function as:
```
[output] = calllib('libname', 'function_name', <input arguments>)
```
This approach works for hardware management function (for example `OptotrakGetStatus()` ), but it doesn't work on data handling functions, such as `DataGetLatest3D()`. This is due to the [limitations of Matlab's shared library support](https://www.mathworks.com/help/matlab/matlab_external/limitations-to-shared-library-support.html). When using this feature, programmers [can find recommendations](http://blogs.mathworks.com/loren/2011/02/03/creating-c-shared-libraries-and-dlls/) for implementing their functions in C as a shared library, not to use functions that have a changing number of arguments, or pointer arguments. Also, Matlab doesn't support passing nested structures, and with the pointer arguments, there is no convenient error management: if a piece of code writes outside its allocated memory range, it will crash Matlab.

Needless to say, when looking at the NDI Optotrak API manual, you will find that all the functions that access data are written with pointer arguments. Sometimes, especially with the data buffer handling functions, the data is not even organised into structure, the manual just tells you to allocate a piece of memory to a `void *`, and hope for the best. 

This lead me to write data management functions as `.mex*` files, which call an API function, and then re-organises the data in a way that is easier to handle with Matlab: these functions are now returning the data in a 2D array, and I also replaced BAD_FLOAT with a NaN for markers that are not visible in each frame.



