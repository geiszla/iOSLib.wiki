## Variables
_int_ **Id** - Primary key of photo from Photos.sqlite's ZGENERICASSET table.  
_string_ **Name** - Name of photo (E.g. IMG_1254)  
_string_ **Extension** - Extension of photo (E.g. JPG)  
_string_ **MediaType** - "Photo" or "Video"  
_string_ **FileType** - File type (E.g. public.jpeg)  

_iDevice_ **Device** - Parent device of Photo object  
_string_ **Path** - Path of photo on the device  
_int_ **Size** - Size of photo in bytes  

_DateTime_ **CreationTime** - Creation date and time   
_DateTime_ **ModificationTime** - Modification date and time  
_List\<Album>_ **AlbumList** - List of albums the photo is in 
***

## Functions
_void_ **Save**(_string_ savePath) - Saves photo from device to the computer to the specified path along with its basic properties in an xml.  

Example:  
```c#   
string desktopPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
devices[0].Photos.PhotoList[0].Save(desktopPath);
```
<br />

_void_ **Remove**() - Removes photo from device (restart Photos.app to see changes).  

Example:  
```c#   
devices[0].Photos.PhotoList.Where(x => x.Name == "IMG_1833").FirstOrDefault().Remove();
```
<br />

_string_ **GetProperty**(_string_ propertyName) - Gets photo properties from Photos.sqlite from "ZGENERICASSET" and "ZADDITIONALASSETATTRIBUTES" tables (for search in other tables see [Photos.CustomDatabaseSearch()](https://github.com/geiszla/iOSLib/wiki/Photos#functions)).

Example:  
```c#   
string returnedProperty = devices[0].Photos.PhotoList[0].GetProperty("ZORIGINALHEIGHT");
```
***