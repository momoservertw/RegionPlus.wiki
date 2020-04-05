Using the block size to limit players' residence size just like GriefPrevention.  
***
**Index:**  
- [Points](#Points)
***
## Points
> The default points for difference groups.  
> Permission: regionplus.points.group.GROUP  
```
Points:
  Enable: false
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
  * **Ignore-XYZ** - If the residence is not infinite height, it will not be counted in limit points.  It is useful for changing residence setting "IgnoreY = false" to "IgnoreY = true".  
* **All-Areas**  
  * **Enable** - It will check every areas in one residence. Because of two area may in the same location, I'm not recommend using multiple areas. You can set the "MaxAreasPerResidence: 0" in residence groups.yml  to prevent players creating multiple areas. And only use subzone to allow players to set different residence permissions.  
  * **Ignore-Within-Area** - Ignore the area which is in another area.  
* **Groups**  
  * **Default** - The default group. You shouldn't remove it.  
    * **Display** - The placeholder of "%points_group%" in message.  
    * **Limit** - The number of block limit.  
***