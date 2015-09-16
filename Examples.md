## Remove old photos
```c#
using System.Linq;

List<iDevice> devices = iOSLib.GetDevices();
devices[0].Connect();
devices[0].GetPhotos();

DateTime lastYear = DateTime.Now.AddYears(-1);
List<Photo> removeList = devices[0].Photos.Photolist
    .Where(x => x.CreationDate < lastYear);
devices[0].Photos.RemovePhotos(removeList);

devices[0].Disconnect();
```