Using the block size to limit players' residence size just like GriefPrevention.  
***
**Index:**  
- [Residence Points](#Residence-Points)
***
## Residence Points
> The residence block limit for difference groups. You can add your own groups.  
> Permission: regionplus.points.group.GROUP  
```
Points:
  Enable: false
  Select-Info: true
  Check:
    Mode: 'XZ'
    Ignore-XYZ: true
    All-Areas:
      Enable: false
      Ignore-Within-Area: false
  Groups:
    # The default group. You shouldn't remove it.
    Default:
      # The placeholder of "%points_group%" in message.
      Display: "&a&lDefault"
      # The number of block limit.
      Limit: 10000
    MB:
      Display: "&a&lMB"
      Limit: 14400
    VIP:
      Display: "&b&lVIP"
      Limit: 25000
    MVP:
      Display: "&d&lMVP"
      Limit: 115200
    GOD:
      Display: "&e&lGOD"
      Limit: 270,000  
```
* **Check**  
  * **Mode** - The checking mode of points. Support: XYZ, XZ  
  * **Select-Info** - Send points message when using residence select tool.  
  * **Ignore-XYZ** - It will not count the points if the residence are not infinite height. It is useful for changing residence "IgnoreY" setting 'false' to 'true'.  
* **All-Areas**  
  * **Enable** - It will check every areas in one residence. Because of two area may in the same location, I'm not recommend using multiple areas. You can set the "MaxAreasPerResidence: 0" in residence groups.yml  to prevent players creating multiple areas. And only use subzone to allow players to set different residence permissions.  
  * **Ignore-Within-Area** - Ignore the area which is in another area.  
* **Groups**  
  * **Default** - The default group. You shouldn't remove it.  
    * **Display** - The placeholder of "%points_group%" in message.  
    * **Limit** - The number of block limit.  
***