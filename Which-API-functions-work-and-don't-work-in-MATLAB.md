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
|`DataBufferInitializeMem()`| No | While technically this works, the pointer will not be accessible and will crash Matlab as soon as something else wants to use it. |
|`DataBufferSpoolData()`| Yes | Works. |
|`DataBufferStart()`| Yes | Works. |
|`DataBufferStop ()`| Yes | Works. |
|`DataBufferWriteData()`| Yes | Works. |
|`DataGetNextTransforms()`| No | This uses a nested structure. Use `DataGetNextTransforms2_as_array()` instead. |
|`DataGetLatest3D`| No | Uses a structure array as a return variable. Use `DataGetLatest3d_as_array()` instead. |
|`DataGetLatestCentroid()`| No | Raw data is not is not accessible directly from the toolbox. |
|`DataGetLatestOdauRaw()`| ? | Untested. Most probably won't work. |
|`DataGetLatestRaw()`| No | Raw data is not is not accessible directly from the toolbox. |
|`DataGetLatestTransforms()`| No | This uses a nested structure. Use `DataGetLatestTransforms2_as_array` instead. |
|`DataGetLatestTransforms2()`| No | Returns data in a structure array. Use `DataGetLatestTransforms2_as_array` instead. |
|`DataGetNext3D()`| No | Returns data in a structure array. Use `DataGetNext3D_as_array()` instead. |
|`DataGetNextCentroid()`| No | Raw data is not is not accessible directly from the toolbox. |
|`DataGetNextOdauRaw()`| ? | Untested. |
|`DataGetNextRaw()`| No | Raw data is not is not accessible directly from the toolbox. |
|`DataGetNextTransforms2()`| No | Returns data in structure arrays. Use `DataGetNextTransforms2_as_array()` instead. |
|`DataIsReady()`| Yes | Works, but repeatedly calling it can cause communication errors (with API v3.14). |
|`DataReceiveLatest3D()`| No | Returns structure arrays. |
|`DataReceiveLatestCentroid()`| No | Raw data is not is not accessible directly from the toolbox. |
|`DataReceiveLatestOdauRaw()`| ? | Untested. |
|`DataReceiveLatestRaw()`| No | Raw data is not is not accessible directly from the toolbox. |
|`DataReceiveLatestTransforms()`| No | Returns nested structures. |
|`DataReceiveLatestTransforms2()`| No | Returns structure arrays. |
|`DetermineEuler()`| ? | Untested, but should work. |
|`DetermineR()`| ? | Untested, but should work. |
|`FileClose()`| Yes | Works. |
|`FileCloseAll()`| Yes | Works. |
|`FileConvert()`| Yes | Works, but only on a properly initialised system. |
|`FileOpen()`| ? | Untested, but should work. |
|`FileOpenAll()`| ? | Untested, but should work. |
|`FileRead()`| ? | Untested. Most probably won't work. |
|`FileReadAll()`| ? | Untested. Won't work. |
|`FileWrite()`| ? | Untested. |
|`FileWriteAll()`| ? | Untested. |
|`InverseXfrm()`| ? | Untested, but it should work. |
|`nOptotrakAlignSystem()`| Yes | While this works, using `optotrak_align_my_system()` is recommended. |
|`nOptotrakCalibRigSystem()`| No | Use `optotrak_align_my_system()` instead. |
|`nOptotrakRegisterSystem()`| Yes | Use `optotrak_align_my_system()` instead. |
|`OdauGetStatus()`| ? | Untested. |
|`OdauSaveCollectionToFile()`| ? | Untested. |
|`OdauSetAnalogOutputs()`| ? | Untested. |
|`OdauSetDigitalOutputs()`| ? | Untested. |
|`OdauSetTimer()`| ? | Untested. |
|`OdauSetupCollection()`| ? | Untested. |
|`OdauSetupCollectionFromFile()`| ? | Untested, but it should work. |
|`OptotrakLoadAutoScale()`| ? | Untested, but should work. |
|`OptotrakActivateMarkers()`| Yes | Works. |
|`OptotrakChangeCameraFOR()`| ? | Untested, but it should work. |
|`OptotrakConvertCentroidAndStatusTo3D()`| No | Uses structure arrays. |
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
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
|``|  |  |
