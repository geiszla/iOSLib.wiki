## Constructor
Use [**iDevice.GetPhotos**()](https://github.com/geiszla/iOSLib/wiki/iDevice) to create instance on current device.

Example:  
```c#         
using System.Collections.Generic;

List<iDevice> devices = iOSLib.GetDevices();            
devices[0].Connect();
devices[0].GetPhotos();
// Working with photos and videos
devices[0].Disconnect();
```
***

## Variables
_long_ **Count** - Number of photos and videos in the photo list (updated by Photos.RefreshList() and [iDevice.GetPhotos()](https://github.com/geiszla/iOSLib/wiki/iDevice))    
_List\<Photo>_ **PhotoList** - List\<Photo> object holding all the photos and videos read from iDevice
***

## Functions
_void_ **RefreshDatabase**() - Copies Photos.sqlite from device to [iOSLib.TempFolder](https://github.com/geiszla/iOSLib/wiki/iOSLib), replaces the old one and updates count.  

Example:  
```c#         
devices[0].Photos.RefreshDatabase();
```
<br />
  
_bool_ **Exists**(_Photo_ photo) - Checks if Photo object exists in the photo list (can check either a photo from a device or a user made photo object from the computer).   

Example:  
```c#         
bool photoExists = devices[0].Photos.Exists(devices[0].Photos.PhotoList[0]);
``` 
<br />

_void_ **SavePhotos**(_List\<Photo>_ photoList, _string_ savePath) - Saves multiple photos or videos from device to the specified folder along with their basic properties in an xml (can save photos from multiple devices at once).

Example:  
```c#         
using System.Linq;

string desktopPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
List<Photo> savedPhotoList = devices[0].Photos.PhotoList.Concat(devices[1].Photos.PhotoList).ToList();
devices[0].Photos.SavePhotos(savedPhotoList, desktopPath + @"\Saved Photos");
```    
<br />
 
_void_ **RemovePhotos**(_List\<Photo>_ photoList) - Removes multiple photos or videos from a device (can remove photos from photolist with photos from multiple devices, restart Photos.app to see changes).  

Example:  
```c#         
List<Photo> removedPhotoList = new List<Photo> { devices[0].Photos.PhotoList[0], devices[0].Photos.PhotoList[1] };
devices[0].Photos.RemovePhotos(removedPhotoList);
``` 
<br />
   
_string_ **CustomDatabaseSearch**(_string_ tableName, _string_ columnName, _string_ primaryKeyName, _string_ primaryKeyValue) - Searches photo database with custom search options.   

Example:  
```c#         
string customProperty = devices[0].Photos.CustomDatabaseSearch("Z_PRIMARYKEY", "Z_MAX", "Z_ENT", "1");
```  
***