If you type `help <function_name>`, you'll get these helper hints in Matlab. While this is no substitute to the API manual, I found these useful as quick reminders on what these functions do. I also added everything here as a single page, so you can search on it easier. If you can't find a function, it's worth checking the [convenience scripts and wrapper functions](Convenience-scripts-and-wrapper-functions) page too.
A bit of help with the terminology: 'Centroid' is raw data, which includes the centroids only. Conversely 'raw' data is full raw data, which includes the centroids and their statuses. The ODAU raw data means sample values.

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
# 