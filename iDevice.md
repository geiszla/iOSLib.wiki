## Constructor
**iDevice**(_string_ udid) - Creates an iDevice instance. This is included in iOSLib.GetDevices(), so you **don't have to use it** normally.

Example:  
```c#
string udid = "e0101010d38bde8e6740011211af315301010223";
iDevice newDevice = new iDevice(udid);
```
***

## Variables
_string_ **Udid** - Unique identifier of the iDevice.    
_Photos_ **Photos** - All the photo related variables and functions are located here. It is created by GetPhotos() function.
***

##Functions
_void_ **Connect**() - Connects to the device using idevice_new function. Needs to be disconnected with Disconnect() after use.    
_void_ **Disconnect**() - Disconnects device and frees all the unnecessary variables. Recommended to use to avoid memory leakage.

Example:  
```c#
using System.Collections.Generic;

List<iDevice> devices = iOSLib.GetDevices();            
devices[0].Connect();
// Working with the device
devices[0].Disconnect();
```

_void_ **GetPhotos**() - Copies Photos.sqlite file from /var/mobile/Media/PhotoData folder from the device to [iOSLib.TempFolder](https://github.com/geiszla/iOSLib/wiki/iOSLib) and reads the photos from it creating [iDevice.Photos](https://github.com/geiszla/iOSLib/wiki/Photos) object on the current iDevice.

Example:  
```c#         
devices[0].GetPhotos();
```
***