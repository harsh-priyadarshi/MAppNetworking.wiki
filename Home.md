## Welcome to the MAppNetworking wiki!

### Setup
1. Import Photon Unity Networking plugin from [here](https://assetstore.unity.com/packages/tools/network/photon-unity-networking-classic-free-1786).
2. Setup pun using valid Photon App Id.
3. Import MAppNetworking Package.
4. Drop MAppNetworking prefab at the bottom of hierarchy.
5. If prompted to import TMP essentials, click on import. If you are getting null references, go to Assets > Reimport All.
6. Go to Tools > MAppNetworking > Initialize. This tool applies syncing scripts to objects that you need to synchronise.
7. As per requirement choose the settings and click on setup. You need to make sure you apply the configuration on each object that you need to synchronise.

Note: Here is one change that may be breaking.
Once you click on setup, it will select all objects under consideration that have the `ColorGrabbable.cs` script attached, and replace `ColorGrabbable` component on each of those objects with `GrabbableSync`, which is a subclass of `ColorGrabbable`.

### Scripting API
* **Toggle networking interface:** `public void ToggleMeetingInterface(bool val)`. This function is available in `MeetingRoomInterface.cs` class.
* **Events:**
1. Define a variable of `public const byte` type for each type of event that you need to raise inside the `EventsCentral.cs` script.
```C#
public const byte measurementEventCode = 102;
```
2. Raise event: Create an array of objects and store all data that you need to send in that array. Here is an example:
```C#
public void ShareCurrentMeasurement()
{
   ///Do measurement. Then share data
   object[] content = new object[3];
   content[0] = transform.position;
   content[1] = true;
   content[2] = 5.0f;
   PhotonNetwork.RaiseEvent(EventsCentral.measurementEventCode, content, true, new RaiseEventOptions() { Receivers = ReceiverGroup.Others });
}
```
If you don't need to send any data, pass null for content. Refer to [this link](https://doc.photonengine.com/en-us/realtime/current/reference/serialization-in-photon) to check which types are serializable. Note that this function need not be inside `EventsCentral` class.

3. Receive event:
```C#
private void OnEvent(byte eventcode, object content, int senderid)
{
   switch (eventcode)
   {
      case measurementEventCode:
      vector3 position = (vector3)content[0];
      bool secondVariable = (bool)content[1];
      float thirdVariable = (float)content[2];
      RemoteShareMeasurementGraphic(position, secondVar, thirdVar);
      break;
    }
}
``` 
4. Remote version of local function:
```C#
public void RemoteShareMeasurementGraphic(vector3 position, bool secondVar, float thirdVar)
{
   ///Receive data in params
   ///Now use that to do measurement
}
```

Note that you need to raise event for each type of action by a user that does more than just move objects, which can include some member variable changes.