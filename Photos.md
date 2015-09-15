## Constructor
Use [**iDevice.GetPhotos**()](https://github.com/geiszla/iOSLib/wiki/iDevice) to create instance on current device.
***

## Variables
_long_ **Count** - Number of photos and videos in the photo list (updated by Photos.RefreshList() and [iDevice.GetPhotos()](https://github.com/geiszla/iOSLib/wiki/iDevice))    
_List\<Photo>_ **PhotoList** - List\<Photo> object holding all the photos and videos read from iDevice
***

## Functions
_void_ **RefreshDatabase**() - Copies Photos.sqlite from the device to [iOSLib.TempFolder](https://github.com/geiszla/iOSLib/wiki/iOSLib), replaces the old one and updates count.  
  
_bool_ **Exists**(_Photo_ photo) - Checks if Photo object exists in the photo list (can check either a photo from a device or a user made photo object from the computer).    

_void_ **SavePhotos**(_List\<Photo>_ photoList, _string_ savePath) - Saves multiple photos or videos from the device to a specific folder along with their basic properties in an xml (can save photos from multiple devices at once).   
 
_void_ **RemovePhotos**(_List\<Photo>_ photoList) - Removes multiple photos or videos from a device (can remove photos from photolist with photos from multiple devices, restart Photos.app to see changes).  
   
_string_ **CustomDatabaseSearch**(_string_ tableName, _string_ columnName, _string_ primaryKeyName, _string_ primaryKeyValue) - Searches photo database with custom search options.    

Examples:  
```c#         
using System.Collections.Generic;
using System.Linq;

List<iDevice> devices = iOSLib.GetDevices();            
devices[0].Connect();
devices[0].GetPhotos()

//Refresh Database
devices[0].Photos.RefreshDatabase();

// Save photos
string desktopPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
List<Photo> savedPhotoList = devices[0].Photos.PhotoList.Concat(devices[1].Photos.PhotoList).ToList();
devices[0].Photos.SavePhotos(savedPhotoList, desktopPath + @"\Saved Photos");

// Remove photos
List<Photo> removedPhotoList = new List<Photo> { devices[0].Photos.PhotoList[0], devices[0].Photos.PhotoList[1] };
devices[0].Photos.RemovePhotos(removedPhotoList);

// Database search
string customProperty = devices[0].Photos.CustomDatabaseSearch("Z_PRIMARYKEY", "Z_MAX", "Z_ENT", "1");

devices[0].Disconnect();
```
***