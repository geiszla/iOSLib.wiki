# iOSLib Documentation

## iOSLib
_static string_ **TempFolder** - Folder to copy photos.sqlite temporarily
_<br />static List\<iDevice>_ **GetDevices**() - Search for connected iOS devices
## iDevice  
**iDevice**(_string_ udid) - Creates an iDevice instance (usually done by _iOSLib.**GetDevices**()_)

_string_ **Udid** - Unique identifier of the iDevice  
_Photos_ **Photos** - Photos object, made by GetPhotos()  

_void_ **Connect**() - Connect to the device  
_void_ **Disconnect**() - Disconnect from the device  
_void_ **GetPhotos**() - Get photos from the device

## Photos
_long_ **Count** - Number of photos in the photo list  
_List\<Photo>_ **PhotoList** - List of photos  

_void_ **RefreshDatabase**() - Refreshes photo database  
_bool_ **Exists**(_Photo_ photo) - Checks for Photo object in the photo list  
_void_ **SavePhotos**(_List\<Photo>_ photoList, _string_ savePath) - Save multiple photos to disk  
_void_ **RemovePhotos**(_List\<Photo>_ photoList) - Remove multiple photos from the device (permanent) 
_string_ **CustomDatabaseSearch**(_string_ tableName, _string_ columnName, _string_ primaryKeyName, _string_ primaryKeyValue) - Searches photo database for attribute

## Photo
_int_ **Id** - Primary key of photo from Photos.sqlite  
_string_ **Name** - Name of photo (E.g. IMG_1254)  
_string_ **Extension** - Extension of photo (E.g. JPG)  
_string_ **MediaType** - "Photo" or "Video"  
_string_ **FileType** - File type (E.g. public.jpeg)  

_iDevice_ **Device** - Parent device of Photo object  
_string_ **Path** - Path of the photo on the device  
_int_ **Size** - Size of the photo in bytes  

_DateTime_ **CreationTime** - Creation date and time   
_DateTime_ **ModificationTime** - Modification date and time  
_List\<Album>_ **AlbumList** - List of albums the photo is in  

_void_ **Save**(_string_ savePath) - Save photo to the disk  
_void_ **Remove**() - Remove photo from the device (permanent)  
_string_ **GetProperty**(_string_ propertyName) - Get a property of the photo

## Album
_int_ **Id** - Primary key of album from Photos.sqlite  
_string_ **Name** - Name of album (E.g. Instagram)