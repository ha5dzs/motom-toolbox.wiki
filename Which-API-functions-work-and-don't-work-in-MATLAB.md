This page is a compilation of what works properly with this toolbox, and which functions are either not implemented, or completely dysfunctional.
# Generally
Out of the API, anything should work that doesn't require the use of unions, structure arrays, or nested structures. Simple variable types, such as floats, strings and others should work without issues.  
Data handling functions that require pre-allocated memory pointers will not work directly.

# API functions
| API function name | Works? | Why? |
|---|---|---|
|`CombineXfrms()`| ? | Untested, but it should work.|
|`CvtQuatToRotationMatrix()`| No | Only Euler angles are implemented for rigid body tracking. |
|`CvtRotationMatrixToQuat()`| No | Only Euler angles are implemented for rigid body tracking. |
|`DataBufferAbortSpooling()`| Yes | Works. |
|`DataBufferInitializeFile()`| Yes | Works. |
|`DataBufferInitializeMem()`| No | While technically this works, the pointer will not be accessible and will crash Matlab. |
|`DataBufferSpoolData()`| Yes | Works. |
|`DataBufferStart()`| Yes | Works. |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
