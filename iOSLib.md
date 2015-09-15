_static string_ **TempFolder** - Folder to copy Photos.sqlite temporarily during operations with the database. Default value is %AppData%\iOSLib.

Example:  
```c#
string appDataPath = Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData);
iOSLib.TempFolder = appDataPath + @"\MyAppTemp";
```

***
<br />
_static List\<iDevice>_ **GetDevices**() - Searches for iDevices using idevice_get_device_list function and returns them in a List<iDevice> object.    

Example:  
```c#
using System.Collections.Generic;

List<iDevice> devices = iOSLib.GetDevices();
foreach (iDevice device in devices)
{
    Console.WriteLine("Found device: " + device.Udid);
}
```
