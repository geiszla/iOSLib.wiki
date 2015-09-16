## Remove old photos
```c#
using System.Collections.Generic;
using System.Linq;

List<iDevice> devices = iOSLib.GetDevices();
devices[0].Connect();
devices[0].GetPhotos();

DateTime lastYear = DateTime.Now.AddYears(-1);
List<Photo> removeList = devices[0].Photos.PhotoList
    .Where(x => x.CreationDate < lastYear).ToLost();
devices[0].Photos.RemovePhotos(removeList);

devices[0].Disconnect();
```

## Save photos from a specific album
```c#
using System.Collections.Generic;
using System.Linq;

List<iDevice> devices = iOSLib.GetDevices();
devices[0].Connect();
devices[0].GetPhotos();

List<Photo> saveList = devices[0].Photos.PhotoList
    .Where(x => x.Album.Name == "Instagram");
devices[0].Photos.SavePhotos(saveList);

devices[0].Disconnect();
```