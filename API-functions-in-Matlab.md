If you type `help <function_name>`, you'll get these helper hints in Matlab. While this is no substitute to the API manual, I found these useful as quick reminders on what these functions do. I also added everything here as a single page, so you can search on it easier. If you can't find a function, it's worth checking the [convenience scripts and wrapper functions](Convenience-scripts-and-wrapper-functions) page too.
A bit of help with the terminology: 'Centroid' is raw data, which includes the centroids only. Conversely 'raw' data is 'full raw' data, which includes the centroids and their statuses in a single structure. The ODAU raw data means sample values.

# CombineXfrms
```
function [fail, pdtXfrm1, pdtXfrm2, pdtNewXfrm] = CombineXfrms(pdtXfrm1, pdtXfrm2, pdtNewXfrm)
%COMBINEXFRMS Combine two Euler angle transformations into one.
%   —> pdtXfrm1 First Euler angle Transform
%   -> pdtXfrm2 Second Euler angle transform
%   —> pdtNewXfrm is where the result goes.
% Note that this function has no return value so there is no way to find out if it crashes, apart from checking the transformed values themselves.
```
# CvtQuatToRotationMatrix
```
function [ fail, pdtQuatRot, pdtRotMatrix ] = CvtQuatToRotationMatrix( pdtQuatRot, pdtRotMatrix )
%CVTQUATTOROTATIONMATRIX This function converts a quaternion matrix to a rotation matrix
% Do not use structure arrays in this, execute for each marker!
%   -> pdtQuatRot is the quaternion matrix to be converted
%   -> pdtRotMatrix is the output of this function, 3-by-3 elements
%   fail is the return value of the function. Since the function is initialised as void type, I gave it a constant 0.
%   You have to manually check whether the function failed, by inspecting the output values.
```
# CvtRotationMatrixToQuat
```
function [ fail, pdtQuatRot, pdtRotMatrix ] = CvtRotationMatrixToQuat( pdtQuatRot, pdtRotMatrix )
%CVTROTATIONMATRIXTOQUAT This function converts a rotation matrix to quaternion format
% Do not use structure arrays in this, execute for each marker!
%   -> pdtQuatRot is where the results will go in quaternion format
%   -> pdtRotMatrix is the input rotation matrix data, 3-by-3 elements.
%   fail is the return value of the function. Since the function is initialised as void type, I gave it a constant 0.
% You have to manually inspect whether the function failed, by checking the output values for example.
```
# DataBufferAbortSpooling
```
function [ fail ] = DataBufferAbortSpooling()
%DATABUFFERABORTSPOOLING This function allows you to stop tranfserring data (i.e. 'spooling') the associated destination from the Optotrak system
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataBufferInitializeFile
```
function [uDataId, pszFileName] = DataBufferInitializeFile(uDataId, pszFileName)
%DataBufferInitializeFile is the function that opens the file where the
%data will be saved.
%   -> uDataId is the device identifier, as follows:
%       0: OPTOTRAK
%       1: DATA_PROPRIETOR, but this wasn't in the manual
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   pszFileName is the file name with path.
```
# DataBufferInitializeMem
```
function [ fail, uDataId, pMemory ] = DataBufferInitializeMem( uDataId, pMemory )
%DATABUFFERINITIALIZEMEM This function reserves memory for the data buffer to be downloaded.
%   -> uDataId is the device identifier, as follows:
%       0: OPTOTRAK
%       1: DATA_PROPRIETOR, but this wasn't in the manual
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   -> pMemory is a piece of memory where the data will be stored to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataBufferSpoolData
```
function [ fail, puSpoolStatus ] = DataBufferSpoolData( puSpoolStatus )
%DATABUFFERSPOOLDATA This function downloads (or 'spools') data to the locations you have initialised previously.
% This operation downloads the contents of the buffer completely until the time the funciton was called at without you having to do anything.
% Afterwards, it destroys the links to the destinations you specified, so you will have to re-initialise them
%   -> puSpoolStatus is an error indicator telling you if something went wrong during the download. 0 for everything OK, non-zero values for an error.
%       There is no definition on what the error codes are, so try using OptotrakGetErrorString()
%   Detailed explanation goes here
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.

```
# DataBufferStart
```
function [ fail ] = DataBufferStart(  )
%DATABUFFERSTART This function starts the downloading ('spooling') the data from the Optotrak device to all the allocated locations on the host computer.
% Use this function together with DataBufferWriteData() and DataBufferStop().
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataBufferStop
```
function [ fail ] = DataBufferStop(  )
%DATABUFFERSTOP Stops the transfer of data from the Optotrak device to the computer.
% This function is useful when you want to stop transferring the data prematurely for some reason.
% You still have to wait until DataBufferWriteData() says so.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataBufferWriteData
```
function [ fail, puRealTimeData, puSpoolComplete, puSpoolStatus, pulFramesBuffered ] = DataBufferWriteData( puRealTimeData, puSpoolComplete, puSpoolStatus, pulFramesBuffered )
%DATABUFFERWRITEDATA This is the function that 'catches' data from the Optotrak,
% and it puts it to the correct destinations, which you have previously initialised using DataBufferInitializeFile() or DataBufferInitializeMem()
% WARNING: This function will toss data away if you don't initialise destinations!
%   -> puRealTimeData tells you if there is some real-time data to be received
%       0: There is no data available
% nonzero: There is data available
%   -> puSpoolComplete tells you whether the operation is completed
%       0: The operation is still in progress
% nonzero: The operation is complete
%   -> puSpoolStatus is an error indicator. It's 16 bits long, and the least significant byte contains the error type, and the upper byte contains the device ID.
%       Device IDs are:
%           0: OPTOTRAK
%           1: DATA_PROPRIETOR
%           2: ODAU1
%           3: ODAU2
%           4: ODAU3
%           5: ODAU4
%       Error codes:
%           Not sure which ones these are in the header file. Maybe a better option is OptotrakGetErrorString()?
%   -> pulFramesBuffered is the number of frames completed in the operation. This is ideal for making progress bars.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetNextTransforms
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetNextTransforms( puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETNEXTTRANSFORMS This function gets you the next frame of acquired rigid body data
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of ridid body transforms found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the 6D data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetLatest3D
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetLatest3D( puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETLATEST3D This function fetches the latest 3D position of the markers.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of markers found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the X-Y-Z data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetLatestCentroid
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetLatestCentroid( puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETLATESTCENTROID This function gets the latest centroid data
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of markers found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puflags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the centroid data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetLatestOdauRaw
```
unction [ fail, nOdauId, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetLatestOdauRaw( nOdauId, puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETLATESTODAURAW Get the latest collected data from a specified ODAU.
%   -> nOdauId is the ODAU selected, as follows:
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the amount of data collected
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the Odau data will be written to, not sure what format to use, so it's initialised as void.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetLatestRaw
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetLatestRaw( puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETLATESTRAW This function gets you the latest acquired raw data
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of markers found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the pixel data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetLatestTransforms
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetLatestTransforms( puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETLATESTTRANSFORMS This function gets you the latest acquired rigid body data
% This function uses nested structures, so use DataGetLatestTransforms2, where the 3D and the 3D stuff is separated.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of ridid body transforms found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the 6D data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetLatestTransforms2
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest6d, pDataDest3d ] = DataGetLatestTransforms2( puFrameNumber, puElements, puFlags, pDataDest6d, pDataDest3d )
%DATAGETLATESTTRANSFORMS2 This function obtains both the 3D and 6D rigid body transforms that has been captured.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of ridid body transforms found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest6d is where the calculated ridid bodies will be stored to
%   -> pDataDest3D is where the calculated X-Y-Z coordinates will be saved to
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetNext3D
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetNext3D( puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETNEXT3D This function fetches the next frame of 3D positions of the markers.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of markers found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the X-Y-Z data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetNextCentroid
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetNextCentroid( puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETNEXTCENTROID This function gets the next frame of centroid data
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of markers found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puflags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the centroid data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetNextOdauRaw
```
function [ fail, nOdauId, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetNextOdauRaw( nOdauId, puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETNEXTODAURAW Get the next frame of collected data from a specified ODAU.
%   -> nOdauId is the ODAU selected, as follows:
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the amount of data collected
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the X-Y-Z data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetNextRaw
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataGetNextRaw( puFrameNumber, puElements, puFlags, pDataDest )
%DATAGETNEXTERAW This function gets you the next frame of acquired raw data
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of markers found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its 8 MB buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the pixel data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataGetNextTransforms2
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest6d, pDataDest3d ] = DataGetNextTransforms2( puFrameNumber, puElements, puFlags, pDataDest6d, pDataDest3d )
%DATAGETNEXTTRANSFORMS2 This function obtains both the 3D and 6D rigid body transforms that will be captured in the next frame.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of ridid body transforms found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough, or it didn't fit to its buffer.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest6d is where the calculated ridid bodies will be stored to
%   -> pDataDest3D is where the calculated X-Y-Z coordinates will be saved to
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataIsReady
```
function [ fail ] = DataIsReady(  )
%DATAISREADY Is the data ready? Yes: anything else, No: 0
%   fail: if it's non-zero, you can receive data. if it's zero, then you'll have to wait until there will be data available.
```
# DataReceiveLatest3D
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataReceiveLatest3D( puFrameNumber, puElements, puFlags, pDataDest )
%DATARECEIVELATEST3D This function fetches the previously requested (using RequestLatest3D()) 3D position of the markers.
% Make sure you poll this with DataIsReady(), otherwise you will corrupt data.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of markers found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the X-Y-Z data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataReceiveLatestCentroid
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataReceiveLatestCentroid( puFrameNumber, puElements, puFlags, pDataDest )
%DATARECEIVELATESTCENTROID This function receives the previously requested (using RequestLatestCentroid()) latest centroid data
% Make sure you poll this with DataIsReady(), otherwise you will corrupt data.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of markers found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puflags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the centroid data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataReceiveLatestOdauRaw
```
function [ fail, nOdauId, puFrameNumber, puElements, puFlags, pDataDest ] = DataReceiveLatestOdauRaw( nOdauId, puFrameNumber, puElements, puFlags, pDataDest )
%DATARECEIVELATESTODAURAW Gets the previously requested (using RequestLatestOdauRaw()) latest collected data from a specified ODAU.
% Make sure you poll this with DataIsReady(), otherwise you will corrupt data.
%   -> nOdauId is the ODAU selected, as follows:
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the amount of data collected
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the X-Y-Z data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataReceiveLatestRaw
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataReceiveLatestRaw( puFrameNumber, puElements, puFlags, pDataDest )
%DATARECEIVELATESTRAW This function gets you the previously requested (using RequestLatestRaw()) latest raw data
% Make sure you poll this with DataIsReady(), otherwise you will corrupt data.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of markers found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the pixel data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DataReceiveLatestTransforms
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest ] = DataReceiveLatestTransforms( puFrameNumber, puElements, puFlags, pDataDest )
%DATARECEIVELATESTTRANSFORMS This function gets you the previously requested (using RequestLatestTransforms) latest acquired rigid body data
% This function probably doesn't work with Matlab, because it is uses nested structures. Try calling DataReceiveLatestTransforms2().
% Make sure you poll this with DataIsReady(), otherwise you will corrupt data.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of ridid body transforms found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest is where the 6D data will be written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# 
```
function [ fail, puFrameNumber, puElements, puFlags, pDataDest6d, pDataDest3d ] = DataReceiveLatestTransforms2( puFrameNumber, puElements, puFlags, pDataDest6d, pDataDest3d )
%DATARECEIVELATESTTRANSFORMS2 This function obtains both the 3D and 6D rigid body transforms that has been requested with RequestLatestTransforms()
%(hint: no '2' at the end, becaus this function really just receives the same stuff in two separate buffers).
% Make sure you poll this with DataIsReady(), otherwise you will corrupt data.
%   -> puFrameNumber is a counter of frames since data acquisition began
%   -> puElements is the number of ridid body transforms found in the frame
%   -> puFlags is a status indiator of the Optotrak system. It's a binary mask, so if multiple flags are set, you have to de-compose the number:
%       1 (0x0001): OPTO_BUFFER_OVERRUN is undocumented, but it means that you lost data because you didn't read the buffer often enough.
%       2 (0x0002): OPTO_FRAME_OVERRUN is undocumented
%       4 (0x0004): OPTO_NO_PRE_FRAMES_FLAG is undocumented
%       8 (0x0008): OPTO_SWITCH_DATA_CHANGED_FLAG means you'll have to read out the switch data with RetrieveSwitchData()
%      16 (0x0010): OPTO_TOOL_CONFIG_CHANGED_FLAG means that the device configuration changed.
%      32 (0x0020): OPTO_FRAME_DATA_MISSED_FLAG is undocumented, but one can guess what it means :)
% If you don't use switches in your CERTUS system, don't set the OPTOTRAK_SWITCH_AND_CONFIG_FLAG during OptotrakSetupCollection(). This way, if
% puFlags is non-zero, it can be used as a handy error indicator.
%   -> pDataDest6d is where the calculated ridid bodies will be stored to
%   -> pDataDest3D is where the calculated X-Y-Z coordinates will be saved to
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# DetermineEuler
```
function [ fail, pdtRotMatrix, pdtEulerRot ] = DetermineEuler( pdtRotMatrix, pdtEulerRot )
%DETERMINEEULER This function calculates the Euler angles from the provided rotation matrix.
%   -> pdtRotMatrix is the input, a 3-by-3 element matrix
%   -> pftEulerRot is the output
%   fail is the return value of the function. Since Since the function is initialised as void type, I gave it a constant 0.
% You have to manually inspect whether the function failed, by checking the output values for example.
```
# DetermineR
```
function [ fail, pdtEulerRot, pdtRotMatrix ] = DetermineR( pdtEulerRot, pdtRotMatrix )
%DETERMINER This function calulates the rotations from Euler angles.
%   -> pdtEulerRot is the input Euler angles
%   -> pdtRotMatrix is the output 3-by-3 rotation matrix
%   fail is the return value of the function. Since the function is initialised as void type, I gave it a constant 0.
% You have to manually inspect whether the function failed, by checking the output values for example.
```
# FileClose
```
function [ fail, uFileId ] = FileClose( uFileId )
%FILECLOSE This function closes the data file that has been previously opened by the API.
%   -> uFileId is the id FileOpen() gave the file you opened programmatically.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# FileCloseAll
```
function [ fail, uFileId ] = FileCloseAll( uFileId )
%FILECLOSEALL This function closes the data files that has been previously opened by the API.
% Note that this function is only for things you opened with FileOpenAll().
%   -> uFileId is the id FileOpenAll() gave the file you opened programmatically.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# FileConvert
```
function [ fail, pszInputFileName, pszOutputFileName, uFileType ] = FileConvert( pszInputFileName, pszOutputFileName, uFileType )
%FILECONVERT This function converts raw data to the NDI file format, as follows:
% Optotrak raw data will be converted to 3D positions.
% ODAU raw data will be converted to voltages.
% Make sure that the file is not being opened by anything else at the same time.
%   -> pszInputFileName is the file's name to be converted.
%   -> pszOutputFileName is where the converted file will be saved at.
%   -> uFileType is a binary mask:
%       1: OPTOTRAK_RAW tells the function that the input file is a raw camera file.
%       2: ANALOG_RAW tells the function that the input file is ODAU waveform data.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# FileOpen
```
function [ fail, pszFileName, uFileId, uFileMode, pnItems, pnSubItems, plnFrames, pfFrequency, pszComments, pFileHeader ] = FileOpen( pszFileName, uFileId, uFileMode, pnItems, pnSubItems, plnFrames, pfFrequency, pszComments, pFileHeader )
%FILEOPEN This function opens an NDI floating point file, and reads its header.
%   -> pszFileName is the file's name to be opened
%   -> uFileId is a number you assign to the open file.
%   -> uFileMode can be the following:
%       1: OPEN_READ: Open the file as read-only
%       2: OPEN_WRITE: This setting allows you to tinker with the file.
%   -> pnItems tells you how many items are in the tile. Refer to the file format docs for this.
%   -> pnSubItems tells you how many sub-items are in the file. Refer to the file format docs for this.
%   -> pnFrames tells you how many data frames are in the file
%   -> pfFrequency tells you the sampling rate
%   -> pfzComments will contain the comment field in the file you are reading
%   -> pFileHeader is a C file pointer, pointing to the header of the NDI floating point file.
% Important:
%       -This function can only open 16 files at the same time.
%       -When you open the file in read-write mode, you can meddle with its header only, and not its data.
%       -While NDI gave you the file pointer to provide low-level access to the file header, they recommend not using it.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# FileOpenAll
```
function [ fail, pszFileName, uFileId, uFileMode, pnItems, pnSubItems, pnCharSubItems, pnIntSubItems, pnDoubleSubItems, plnFrames, pfFrequency, pszComments, pFileHeader ] = FileOpenAll( pszFileName, uFileId, uFileMode, pnItems, pnSubItems, pnCharSubItems, pnIntSubItems, pnDoubleSubItems, plnFrames, pfFrequency, pszComments, pFileHeader )
%FILEOPENALL This function opens an NDI floating point file, and gives access to the data.
%   -> pszFileName is the file's name to be opened
%   -> uFileId is a number you assign to the open file.
%   -> uFileMode can be the following:
%       1: OPEN_READ: Open the file as read-only
%       2: OPEN_WRITE: This setting allows you to tinker with the file.
%   -> pnItems tells you how many items are in the tile. Refer to the file format docs for this.
%   -> pnSubItems will be the number of floating-point items in the file
%   -> pnCharSubItems will be the number of byte-type sub-items in the file
%   -> pnIntSubItems will be the number of integer type sub-items in the file
%   -> pnDoubleSubItems will be the number of double type sub-items in the file
%   -> pnFrames tells you how many data frames are in the file
%   -> pfFrequency tells you the sampling rate
%   -> pfzComments will contain the comment field in the file you are reading
%   -> pFileHeader is a C file pointer, pointing to the header of the NDI floating point file.
% Important:
%       -This function can only open 16 files at the same time.
%       -When you open the file in read-write mode, you can meddle with both the header and the data.
%       -While NDI gave you the file pointer to provide low-level access to the file header, they recommend not using it.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# FileRead
```
function [ fail, uFileId, lnStartFrame, uNumberofFrames, pDataDest ] = FileRead( uFileId, lnStartFrame, uNumberofFrames, pDataDest )
%FILEREAD Reads the floating point data data from the specified file
%   -> uFileId is the file indentifier you assigned when you opened the file with either FileOpen() or FileOpenAll()
%   -> lnStartFrame is a frame offset. If you want to read from the beginning of the file, set this to 0.
%   -> uNumberofFrames tells the function how many frames are to be read. You should know how long your file is, by calling FileOpen() or FileOpenAll()
%   -> pDataDest is where the read-out contents go in the memory.
% Important: This function only accesses the floating point data.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# 
```
function [ fail, uFileId, lnStartFrame, uNumberofFrames, pDataDestFloat, pDataDestChar, pDataDestInt, pDataDestDouble ] = FileReadAll( uFileId, lnStartFrame, uNumberofFrames, pDataDestFloat, pDataDestChar, pDataDestInt, pDataDestDouble )
%FILEREADALL This function reads every type of data from the specified file
%   -> uFileId is the file indentifier you assigned when you opened the file with either FileOpen() or FileOpenAll()
%   -> lnStartFrame is a frame offset. If you want to read from the beginning of the file, set this to 0.
%   -> uNumberofFrames tells the function how many frames are to be read. You should know how long your file is, by calling FileOpen() or FileOpenAll()
%   -> pDataDestFloat is where the floating point data gets saved to.
%   -> pDataDestChar is where the character data gets saved to.
%   -> pDataDestInt is where the integer data gets saved to.
%   -> pDataDestDouble is where the double data gets saved to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# FileWrite
```
function [ fail, uFileId, lnStartFrame, uNumberofFrames, pDataSrc ] = FileWrite( uFileId, lnStartFrame, uNumberofFrames, pDataSrc )
%FILEWRITE writes the floating point data data to the specified file
%   -> uFileId is the file indentifier you assigned when you opened the file with either FileOpen() or FileOpenAll()
%   -> lnStartFrame is a frame offset. If you want to write your buffer out from the beginning of the file, set this to 0.
%   -> uNumberofFrames tells the function how many frames are to be written out. You should know how long your file is.
%   -> pDataSrc is the data you want to write out to the opened file.
% Important: This function only saves the floating point data, and make sure that the number of frames written out correspond to what is in the file header. Nothing does this sanity check later-on in the processing chain.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# FileWriteAll
```
function [ fail, uFileId, lnStartFrame, uNumberofFrames, pDataSrcFloat, pDataSrcChar, pDataSrcInt, pDataSrcDouble ] = FileWriteAll( uFileId, lnStartFrame, uNumberofFrames, pDataSrcFloat, pDataSrcChar, pDataSrcInt, pDataSrcDouble )
%FILEWRITEALL This function writes out every type of data to the specified file
%   -> uFileId is the file indentifier you assigned when you opened the file with either FileOpen() or FileOpenAll()
%   -> lnStartFrame is a frame offset. If you want to write out from the beginning your data, set this to 0.
%   -> uNumberofFrames tells the function how many frames are to be written out. You should already know how many frames are there in your data.
%   -> pDataSrcFloat is where the floating point data gets read out from.
%   -> pDataSrcChar is where the character data gets read out from.
%   -> pDataSrcInt is where the integer data gets read out from.
%   -> pDataSrcDouble is where the double data gets read out from.
% Important: Make sure that the number of data items written out correspond to what is in the file header. Nothing does this sanity check later-on in the processing chain.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# InverseXfrm
```
function [ fail, pdtXfrm, pdtInverseXfrm ] = InverseXfrm( pdtXfrm, pdtInverseXfrm )
%INVERSEXFRM This function calculates the inverse Euler angles.
%   -> pdtXfrm is the input
%   -> pdtInverseXfrm is the output
%   fail is the return value of the function. Since the function is initialised as void type, I gave it a constant 0.
% You have to manually inspect whether the function failed, by checking the output values for example.
```
# nOptotrakAlignSystem
```
function [ fail, dtAlignParams, pfRMSError ] = nOptotrakAlignSystem( dtAlignParams, pfRMSError )
%NOPTOTRAKALIGNSYSTEM This function changes the Optotrak's coordinate system, and saves this to a specified camera parameter file.
% Basically, you use a previous recording of a known rigid body to align the camera's coordinate system to the rigid body's corrodinate system.
%   -> dtAlignParams is a parameter structure. It is initialised as follows:
%       char szDataFile is a data file name with a recording of unaligned parameters
%       char szRigidBodyFile is the rigid body file name used for the calibration
%       char szInputCamFile is the file name for the camera settings, prior to alignment
%       char szOutputCamFile is the name of the calibrated camera file which this function will generate
%       char szLogFileName is the calibration log file
%       boolean bVerbose is a binary (0 - anything else) field, which toggles calibration information to the console.
%   -> pfRMSError is a structure where the RMS error of the calibration will be stored.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# nOptotrakCalibRigSystem
```
function [ fail, dtCalibRigParms, pfRMSError ] = nOptotrakCalibRigSystem( dtCalibRigParms, pfRMSError )
%NOPTOTRAKCALIBRIGSYSTEM If you use more than one sensor, this is the function you need to use to align them together.
%   -> dtCalibRigParms is a structure, defined as follows:
%       char pszRawDataFile is the file name of a pre-collected raw data with the unaligned sensors
%       char pszRigidBodyFile is the rigid body definition with which the data above was collected
%       char pszInputCamFile is the file name for the unaligned camera settings
%       char pszOutputCamFile is the file name this function will write the new calibration data to.
%       char szLogFileName is the name of the log file to be written out during calibration
%       boolean bVerbose is a switch (0 vs everything else) that dumps messages to the console.
%   -> pfRMSError is where the calibration RMS error is being saved to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# nOptotrakRegisterSystem
```
function [ fail, dtRegisterParms, pfRMSError ] = nOptotrakRegisterSystem( dtRegisterParms, pfRMSError )
%NOPTOTRAKREGISTERSYSTEM If you use more than one sensor, you'll need to generate camera parameter files.
% The pre-requisite is that you need to record a moving pre-defined rigid body with the un-aligned cameras.
%   -> dtRegisterParms is a stucture, initialised as follows:
%       char szRawDataFile is the file name of the raw data file you previously recorded with the unaligned camera settings
%       char szRigidBodyFile is the file name of the rigid body you used to make the recording you are giving this function to work with
%       char szInputCamFile is the unaligned camera file to be read by this function
%       char szOutputCamFile is the camera file which will hold the correct calibration data generated by this function
%       char szLogFile is the name of the log file to be generated during the calibration process
%       float fXrfmMaxError is the maximum allowable error introduced by the rigid body transformation. Typical value is 0.2...0.5 [mm]. If the error is largen than what you specify here, the function will fail.
%       float fXfrm3dRmsError is a maximum allowable RMS error. Typical value is 0.5...0.75 [mm]. If the error is larger than what you set here, the function will fail.
%       float fSpread1; float fSpread2, float fSpread3: you can specify the minimum volume to be covered during calibration. Set these to 0 if you don't want to use this feature
%       float fMinNumberOfXfrms you can specity how many successful conversions are at least required to the calibration. If the system detects less than this, the function will fail.
%       int nLogFileLevel is a number, as follows:
%           0: REG_NO_LOG_FILE means that nothing will be written to the log
%           1: REG_SUMMARY_LOG_FILE instructs the system to keep things as brief as possible in the log
%           2: REG_DETAILED_LOG_FILE for nerds
%       boolean bCheckCalibration is a binary parameter, if set to a nonzero value, the function will not write the new camera file. This is useful to see if your system needs calibrating.
%       boolean bVerbose is a binary parameter, if set to a nonzero value, it will generate output text to the console
%   -> pfRMSError is the RMS error in the calibration process. This allows you to check whether the calibration was up to standard.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OdauGetStatus
```
function [ fail, nOdauId, pnChannels, pnGain, pnDigitalMode, pfFrameFrequency, pfScanFrequency, pnStreamData, pfCollectionTime, pfPreTriggerTime, puCollFlags, pnFlags ] = OdauGetStatus( nOdauId, pnChannels, pnGain, pnDigitalMode, pfFrameFrequency, pfScanFrequency, pnStreamData, pfCollectionTime, pfPreTriggerTime, puCollFlags, pnFlags )
%ODAUGETSTATUS This function gets all the information available for a selected ODAU device.
% You can adjust these settings with OdauSetupCollection(...) and/or OdauSetupCollectionFromFile(...)
%   -> nOdauId select which ODAU is being queried. It's a binary mask, and the decimal values correspond to:
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   (these listed variables are pointers, and the function writes into them)
%   -> pnChannels is the number of channels
%   -> pnGain is the gain for the analogue channels
%   -> pnDigitalMode is the digital ports' operation, as follows:
%           0 (0x00): ODAU_DIGITAL_PORT_OFF is pretty self-explanatory
%          17 (0x11): ODAU_DIGITAL_INPB_INPA means that both ports are inputs
%          33 (0x21): ODAU_DIGITAL_OUTPB_INPA means that PORTB is output, and PORTA is inptut
%          34 (0x22): ODAU_DIGITAL_OUTPB_OUTPA means that both ports are outputs
%          51 (0x33): Both ports are in mixed mode. No info about this in the header file.
%           4 (0x04): ODAU_DIGITAL_OFFB_MUXA means that PORTB is off, and PORTA is connected internally to the muliplexer
%          20 (0x14): ODAU_DIGITAL_INPB_MUXA means that PORTB is input, and PORTA is connected to the multiplexer
%          36 (0x24): ODAU_DIGITAL_OUTPB_MUXA means that PORTB is output, and PORTA is connected to the multiplexer
%   -> pfFrameFrequency is the frame rate
%   -> pfScanFrequency is the frequency the inputs are being sampled at within a frame
%   -> pnStreamData tells whether the ODAU is continuously streaming data, or holds it in its buffer until you read it out
%       0: the ODAU is holding the data until you read out the buffer
%       1: the ODAU is streaming data automatically
%   -> pfCollectionTime is the time it took to collect the data in the buffer
%   -> pfPreTriggerTime is unimplemented, and is always 0.
%   -> puCollFlags tells you how the analogue inputs are configured:
%       0: All voltages are recorded with respect to the ground (aka unbalanced)
%       1: ODAU_DIFFERENTIAL_FLAG means that the voltages were recorded differentially (aka balanced)
%   -> pnFlags are the values the ODAU was initialised with. It's a binary mask, so the numbers are added if multiple flags are set.
%       (Neither the manual, nor the header file goes into details on how these are organised.)
%
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OdauSaveCollectionToFile
```
function [ fail, pszCollectFile ] = OdauSaveCollectionToFile( pszCollectFile )
%ODAUSAVECOLLECTIONTOFILE This function creates a config file for the ODAU's set-up. This allows you to load/change it manually.
%   -> pszCollectFile is the name of the .ini file you want to save to. Do not add the extension.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OdauSetAnalogOutputs
```
function [ fail, nOdauId, pfVoltage1, pfVoltage2, uChangeMask ] = OdauSetAnalogOutputs( nOdauId, pfVoltage1, pfVoltage2, uChangeMask )
%ODAUSETANALOGOUTPUTS this functions sets the voltages of the two analogue outputs of the ODAU.
% The voltage range is between +5 and -5 Volts.
%   -> nOdauId is the ODAU selected, as follows:
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   -> pfVoltage1 is the voltage value for analogue output channel 1
%   -> pfVoltage2 is the voltage value for analogue output channel 2
%   uChangeMask allows you to select what happens with the channels
%       0: If you set this to 0, then you can read out the current voltage values on both channels.
%       1: Channel 1 is being updated, channel 2 is unchanged.
%       2: Channel 2 is being updated, channel 1 is unchanged.
%       3: Update both channels
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OdauSetDigitalOutputs
```
function [ fail, nOdauId, puDigitalOut, uUpdateMask ] = OdauSetDigitalOutputs( nOdauId, puDigitalOut, uUpdateMask )
%ODAUSETDIGITALOUTPUTS This function allows you to se the digital outputs on the ODAU box.
% The two ports are controlled in a single 8-bit word. The four most significant bits are PORTB, and the four least significant bits are PORTA
% However, note that when you actually get data from the ODAU, this byte will be in the most significant half of a 16-bit word.
%   -> nOdauId is the ODAU selected, as follows:
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   -> puDigitalOut is the byte word with the two ports' bits in.
%   -> uUpdateMask allows you to specify which bits are configured as output (0) or input (1)
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OdauSetTimer
```
function [ fail, nOdauId, uTimer, uMode, ulVal ] = OdauSetTimer( nOdauId, uTimer, uMode, ulVal )
%ODAUSETTIMER This function allows you to set the internal user timer on the ODAU.
%   -> nOdauId is the ODAU selected, as follows:
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   -> uTimer is the user timer. Currently the only legal value is 2. (ODAU_TIMER2)
%   -> uMode sets the operating mode of the timer, as follows, although it's not very well documented:
%       1: ODAU_TIMER_ONE_SHOT is for monostable operation
%       2: ODAU_TIMER_RATE_GEN is presumably for setting frequency instead of period time
%       3: ODAU_TIMER_SQUARE_WAVE is to be used as a functio generator
%       4: ODAU_TIMER_RETRIGGER is undocumented.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OdauSetupCollection
```
function [ fail, nOdauId, nChannels, nGain, nDigitalMode, fFrameFrequency, fScanFrequency, nStreamData, fCollectionTime, fPreTriggerTime, uFlags ] = OdauSetupCollection( nOdauId, nChannels, nGain, nDigitalMode, fFrameFrequency, fScanFrequency, nStreamData, fCollectionTime, fPreTriggerTime, uFlags )
%ODAUSETUPCOLLECTION This function configures the ODAU for data acquisition.
%   -> nOdauId is the ODAU selected, as follows:
%       2: ODAU1
%       3: ODAU2
%       4: ODAU3
%       5: ODAU4
%   -> nChannels is the number of channels to record from. Can select between 1 and 256.
%   -> nGain controls the settings of the built-in amplifier. With the different settings, the voltage range is:
%       1: +/- 10V (gain = 1)
%       5: +/- 2V (gain = 5)
%      10: +/- 1V (gain = 10)
%     100: +/- 100mV (gain = 100)
% Note that the gain is only adjustable to these discrete values.
%   -> pnDigitalMode is the digital ports' operation, as follows:
%           0 (0x00): ODAU_DIGITAL_PORT_OFF is pretty self-explanatory
%          17 (0x11): ODAU_DIGITAL_INPB_INPA means that both ports are inputs
%          33 (0x21): ODAU_DIGITAL_OUTPB_INPA means that PORTB is output, and PORTA is inptut
%          34 (0x22): ODAU_DIGITAL_OUTPB_OUTPA means that both ports are outputs
%          51 (0x33): Both ports are in mixed mode. No info about this in the header file.
%           4 (0x04): ODAU_DIGITAL_OFFB_MUXA means that PORTB is off, and PORTA is connected internally to the muliplexer
%          20 (0x14): ODAU_DIGITAL_INPB_MUXA means that PORTB is input, and PORTA is connected to the multiplexer
%          36 (0x24): ODAU_DIGITAL_OUTPB_MUXA means that PORTB is output, and PORTA is connected to the multiplexer
% A useful feature is that the output ports can be read as inputs, and you can recover the previously sent out bit combination.
%   -> fFrameFrequency is the frequency the ODAU samples all the channels, to collect a frame of data. Ranges between 1 and 100000
%   -> fScanFrequency is the rate which the channels are being scanned within a frame. Ranges between 1 and 100000
% Note that the higher gain you use, the lower your scan frequency can be.
%   -> nStreamData tells the ODAU to:
%       0: Keep the data in the buffer until you read it out
%       1: Stream the collected data continuously
%   -> fCollectionTime tells the ODAU how many seconds of data to collect when using the buffer. Values can be between 1 and 99999.
%   -> fPreTriggerTime is not implemented and it 'must' be 0.
%   -> uFlags specifies how the analogue channes should be handled:
%       0: All voltages are recorded with respect to the ground (aka unbalanced)
%       1: ODAU_DIFFERENTIAL_FLAG means that the voltages were recorded differentially (aka balanced)
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OdauSetupCollectionFromFile
```
function [ fail, pszCollectFile ] = OdauSetupCollectionFromFile( pszCollectFile )
%ODAUSETUPCOLLECTIONFROMFILE This function allows you to configure your ODAU from a specified config file.
%   —> pszCollectFile is the file's name. Please don't use the extension. Standard Windows .ini systax applies:
%       [ODAU 01]
%       Parameter = value
%       ...
% Consult OdauSetupCollection.m for exact parameter description. Remove the 'n', 'f', 'p' to get the sections in the .ini file.
% Also, you can generate your own .ini file with OdauSaveCollectionToFile.m.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakLoadAutoScale
```
function [ fail, pszAutoScaleFile ] = OptotrakLoadAutoScale( pszAutoScaleFile )
%OPTOTRAKLOADAUTOSCALE This function loads the auto scale data from the specified file into the system.
%   -> pszAutoScaleFile is a file name. Do not use it with extensions, so the 'blablabla.nas' file should be called as OptotrakLoadAutoScale( 'blablabla' )
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakActivateMarkers
```
function [ fail ] = OptotrakActivateMarkers()
%OPTOTRAKACTIVATEMARKERS Turns on the IR leds so tracking them could be
%started. There is some delay between calling the function and the markers
%being switched on. This can create some missing data at the beginning of
%acquisition.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.   
```
# OptotrakChangeCameraFOR
```
function [ fail, pszInputCamFile, nNumMarkers, pdtMeasuredPositions, pdtAlignedPositions, pszAlignedCamFile, pdt3dErrors, pfRmsError] = OptotrakChangeCameraFOR( pszInputCamFile, nNumMarkers, pdtMeasuredPositions, pdtAlignedPositions, pszAlignedCamFile, pdt3dErrors, pfRmsError )
%OPTOTRAKCHANGECAMERAFOR Alters the camera's coordinate system. Input
%arguments are:
%   -> pszInputCamFile is the name of the camera file. If this is a zero
%   length string, it will load 'standard.cam'.
%   -> nNumMarkers is the number of markers used.
%   -> pdtAlignedPositions Coordinates in the desired coordinate system
%   -> pdtMeasuredPositions Coordinates stored in the current coordinate system
%   -> pszAlignedCamFile The name of the new camera file
%   -> pdt3dErrors Transforming the alignment introduces errors, this is where they go.
%   -> pfRmsError RMS distance errors from the transformation go here.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
``` 
# OptotrakConvertCentroidAndStatusTo3D
```
function [ fail, pElems3d, pSourceCent, pSourceStatus, pdtDataDest3D ] = OptotrakConvertCentroidAndStatusTo3D( pElems3d, pSourceCent, pSourceStatus, pdtDataDest3D )
%OPTOTRAKCONVERTCENTROIDANDSTATUSTO3D This function converts centroid data to 3D data.
%   Operation is pretty much the same as OptotrakConvertFullRawTo3d( ... ), but with centroids instead of raw data.
%   -> pElems3d is the number of markers that were converted
%   -> pSourceCent is where the centroids are located
%   -> pSourceStatus is where the status is
%   -> pdtDataDest3D is where the 3D data is being written to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakConvertCentroidAndStatusTo6D
```
function [ fail, pElems3d, pElems6d, pSourceCent, pSourceStatus, pdtDataDest3d, pdtDataDest6d ] = OptotrakConvertCentroidAndStatusTo6D( pElems3d, pElems6d, pSourceCent, pSourceStatus, pdtDataDest3d, pdtDataDest6d )
%OPTOTRAKCONVERTCENTROIDANDSTATUSTO6D This function converts a previously captured centroid data frame into 3D and 6D positions, using the ridid body definitions
%   -> pElems3d is the number of markers used in the caputre.
%   -> pElems6d is the number of rigid bodies used in the conversion
%   -> pSourceCent is the source centroids in the previously caputred frame.
%   -> pSourceStatus is the status (the manual is not very talkative on what this actually is on page 100)
%   -> pdtDataDest3d is where the 3D coordinates go
%   -> pdtDataDest6d is where rigid body stuff goes
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakConvertFullRawTo3D
```
function [ fail, pElems3d, pDataSourceFullRaw, pdtDataDest3d ] = OptotrakConvertFullRawTo3D( pElems3d, pDataSourceFullRaw, pdtDataDest3d )
%OPTOTRAKCONVERTFULLRAWTO3D This functions converts a previously captured single frame's full raw data to 3D positions.
%   -> pElems3d is the number of markers that were converted.
%   -> pDataSourceFullRaw is the source of the single frame full raw data
%   -> pdtDataDest3d is the destination Position3D structure the positions are being written into
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakConvertFullRawTo6D
```
function [ fail, pElems3d, pElems6d, pSrcFullRaw, pDst3d, pdtDataDest6d ] = OptotrakConvertFullRawTo6D( pElems3d, pElems6d, pSrcFullRaw, pDst3d, pdtDataDest6d )
%OPTOTRAKCONVERTFULLRAWTO6D This function converts a previously captured full raw data frame into 3D and 6D positions, using the ridid body definitions
%   -> pElems3d is the number of markers that were converted
%   -> pElems6d is the number of rigid bodies that were converted
%   -> pSrcFullRaw is the source of a single frame's worth of full raw data
%   -> pDst3d is a structure where the 3D data is being saved to
%   -> pdtDataDest6d is a structure where the 6D ridid body data is being saved to.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakConvertRawTo3D
```
function [ fail, puElements, pSensorReadings, pdt3DPositions ] = OptotrakConvertRawTo3D( puElements, pSensorReadings, pdt3DPositions )
%OPTOTRAKCONVERTRAWTO3D Converts the camera's raw data to actual 3D
%coordinates.
%   -> puElements is the number of converted markers
%   -> pSensorReadings is the frame of the raw data
%   -> pdt3Dpositions is the coordinate array this function will fill up
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakConvertTransforms
```
function [ fail, puElements, pDataDest6D, pDataDest3D ] = OptotrakConvertTransforms( puElements, pDataDest6D, pDataDest3D )
%OPTOTRAKCONVERTTRANSFORMS Converts a frame of 3D data to a 6D data, using the currently loaded rigid body file.
%   -> puElements is the number of rigid bodies used in the transformation
%   -> pDataDest6D is where your freshly generated data will go
%   -> pDataDest3D is the 3D coordinate array you want to do the transform on.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakDeActivateMarkers
```
function [ fail ] = OptotrakDeActivateMarkers(  )
%OPTOTRAKDEACTIVATEMARKERS Turns off the IR LEDs in the Optotrak system.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakDeviceHandleEnable
```
function [ fail, nDeviceHandleId ] = OptotrakDeviceHandleEnable( nDeviceHandleId )
%OPTOTRAKDEVICEHANDLEENABLE This function enables a device which has the handle specified in the argument
% If you want to capture data from a device, you'll need to enable it. A device can activate markers, LEDs, and TTL devices.
%   -> nDeviceHandleId is the device handle you need to specify
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakDeviceHandleFree
```
function [ fail, nDeviceHandleId ] = OptotrakDeviceHandleFree( nDeviceHandleId )
%OPTOTRAKDEVICEHANDLEFREE This function frees up a device handle, and some memory with it.
% If you decide to re-allocate a device handle for this device, it will get a differen handle.
%   -> nDeviceHandleId is the device handle you no longer use and you want the system to free up the allocated memory.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
# OptotrakDeviceHandleGetNumberProperties
```
function [ fail, nDeviceHandleId, pnProperties ] = OptotrakDeviceHandleGetNumberProperties( nDeviceHandleId, pnProperties )
%OPTOTRAKDEVICEHANDLEGETNUMBERPROPERTIES This function tells you how many properties have been assigned to this device.
% This is useful if you need to pre-allocate memory to store the device properties into.
%   -> nDeviceHandleId is the device handle number
%   -> pnProperties is where the number of properties go, and you can use optotrak_device_handle_property_decoder() to see what this is.
%   fail is the return value of the function. The API docs don't go into details on what this does.
%   So, 0 for all good, and pretty much anything else for fail.
```
