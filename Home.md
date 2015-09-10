# iOSLib Documentation (under construction)
## iOSLib
static string TempFolder
<br />static List\<iDevice> GetDevices()
## iDevice  
**Constructor**  
iDevice(string udid)  

**Variables**  
string Udid  
Photos Photos  

**Functions**  
void Connect()  
void Disconnect()  
void GetPhotos()

## Photos
**Constructor**  
Photos(iDevice currDevice)  

**Variables**  
long Count  
List\<Photo> PhotoList  

**Functions**  
void RefreshDatabase()  
bool Exists(Photo photo)  
void SavePhotos(List<Photo> photoList, string savePath)  
void RemovePhotos(List<Photo> photoList)  
void Restore(string path)  
string CustomDatabaseSearch(string tableName, string columnName, string primaryKeyName, string primaryKeyValue)