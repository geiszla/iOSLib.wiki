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
    .Where(x => x.Album.Name == "Instagram").ToList();
devices[0].Photos.SavePhotos(saveList, @"C:\Users\user\Desktop\Saved\");

devices[0].Disconnect();
```
## Save photos to separate folders by album
```c#
using System.Collections.Generic;
using System.Linq;

List<iDevice> devices = iOSLib.GetDevices();
devices[0].Connect();
devices[0].GetPhotos();

List<Photo> photoList = devices[0].Photos.PhotoList
    .GroupBy(x => x.Album);
foreach(List<Photo> photosByAlbum in photoList)
{
    devices[0].Photos.SavePhotos(photosByAlbum,
        @"C:\Users\user\Desktop\Saved\" + photosByAlbum[0].Album.Name);
}

devices[0].Photos.RemovePhotos(removeList);

devices[0].Disconnect();
```