Adding more features for [Residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-16.11480/).  
***
**Index:**  
- [Settings](#Settings)  
- [Prevent](#Prevent)  
- [Custom Flags](#Custom-Flags)  
- [Points](#Points)  
- [IgnoreY Changed](#IgnoreY-Changed)  
- [Flag Editor](#Flag-Editor)  
- [Message Editor](#Message-Editor)  
***
## Settings
```
Settings:
  All-Areas:
    Enable: false
    Ignore-Within-Area: false
```
* **All-Areas**
  * **Enable** - You can set the "MaxAreasPerResidence: 0" in residence groups.yml  to prevent players creating multiple areas. And only use subzone to allow players to set different residence permissions.
  * **Ignore-Within-Area** - Ignore the area which is in another area.
***
## Prevent
Fixed some bugs and improved the player's gaming experience.  
```
Prevent:
  Potion-Damage: true
  Painting-Destroy: true
  Item-Frame-Destroy: true
  Armor-Stand-Destroy: true
  Zombie-Door-Destruction: true
  Enderman-Pickup-Block: true
  Block-Damage: true
```
* **Potion-Damage** - Prevent potions from killing animals, monsters, and players without residence flags or enabling PVP status in the residence (requires: PvPManager).  
* **Painting-Destroy** - Prevent entities(contains TNT) from destroying paintings in residences without "build" flag.    
* **Item-Frame-Destroy** - Prevent entities(contains TNT) from destroying item_frames in residences without "build" flag.  
* **Armor-Stand-Destroy** - Prevent entities(contains TNT) from destroying Armor_Stand in residences without "build" flag.  
* **Zombie-Door-Destruction** - Prevent zombies from destroying doors in residences without "build" flag.  
* **Enderman-Pickup-Block** - Prevent enderman pickup blocks in the residence without "build" flag.  
* **Block-Damage** - Prevent block damage from explosion in the residence without "tnt" flag.  
***
## Custom Flags
Adding more flags for residence.
```
Custom-Flags:
  SurvivalMechanics:
    Climb: true
    Crawl: true
    Mobkick: true
    Roofhang: true
    Slide: true
    Swim: true
    Wallkick: true
```
* **SurvivalMechanics** - Toggle the features of [SurvivalMechanics](https://www.spigotmc.org/resources/%E2%96%91-survivalmechanics-%E2%96%91-1-9-x-1-16-x-%E2%96%91.26156/).
***
## Points
Using the block size to limit players' residence size just like GriefPrevention.  

> The residence block limit for difference groups. You can add your own groups.  
> Permission: regionplus.points.group.GROUP  
```
Points:
  Enable: false
  Select-Info: true
  Check:
    Ignore-XYZ: true
    All-Areas:
      Enable: false
      Ignore-Within-Area: false
  Groups:
    Default:
      Display: "&a&lDefault"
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
## IgnoreY Changed
Avoid the bugs after you changed the option"IgnoreY" false to true in Residence config.yml.
```
IgnoreY-Changed:
  Return: false
  Expand: false
```
* **Return** - Return the correct money when removing a residence which doesn't ignore-Y.
* **Expand** - Allow expanding residence which doesn't ignore-Y.
***
## Flag Editor
Changing all old residence flag to new one.  
```
Flag-Editor:
  Enable: false
  Settings:
    Auto-Check:
      Enable: false
      Delay: 20
    Max-Edit-Players:
      Limit: 30
      Interval: 1
      Message: true
    Bypass-Missing-Custom-Flags: true
    Check-Bypass-Permission: true
  Default:
    Remove:
      Enable: true
      Only-No-Perms: true
      Ignore-List: []
    Update:
      Enable: true
      Ignore-List: []
  Permissions:
    Remove:
      Enable: true
      Ignore-List: []
```
* **Settings**
  * **Max-Edit-Players**
    * **Limit** - It will delay few seconds and restart editing flags to prevent the server restart while editing flags. Set "0" to disable this feature.  
    * **Interval** - The delay seconds of restart editing flags.
  * **Bypass-Missing-Custom-Flags** - Bypass to remove the missing custom flags.
  * **Check-Bypass-Permission** - Bypass permission: regionplus.bypass.flagsedit
* **Auto-Check** - Automatic check the flags when the server is starting.
* **Default** *【Checking the "Flags.Default" in groups.yml.】*
  * **Remove**
    * **Enable** - Remove the flags that doesn't exist.  
    * **Only-No-Perms** - Only remove the flags that residence owner doesn't have permission to change.  
    * **Ignore-List** - The ignore flags list.  
  * **Update**
    * **Enable** - Add the flags that does exist but the residence doesn't have.  
* **Permissions**  *【Checking the "Flags.Permission" in groups.yml.】*
  * **Remove-No-Perms**  
    * **Enable** - Remove the flags that the residence owner doesn't have permission to change.  
***
## Message Editor
Resetting all old residences' enter / leave messages to default.  
It will be cool to show title bar when players enter residences.  
And then you will need this feature to change old messages.  
```
TitleBar Example
Enter: "&e&lEnter &f%residence %subtitle% &6&lOwner &6%owner"
Leave: "&7Left..."
```
> Bypass permission: regionplus.bypass.messageedit
```
Message-Editor:
  Enable: false
  Settings:
    Check-Bypass-Permission: true
    Message: true
  Groups:
    other:
      Enter:
        - "Welcome %player to %residence, owned by %owner."
      Leave:
        - "Now leaving %residence."
    default:
      Enter:
        - "Welcome %player to %residence, owned by %owner."
      Leave:
        - "Now leaving %residence."
    vip:
      Enter:
        - "Welcome %player to %residence, owned by %owner."
      Leave:
        - "Now leaving %residence."
```
* **Settings**  
  * **Check-Bypass-Permission** - Bypass permission: regionplus.bypass.messageedit  
  * **Message** - Showing the editing progress.  
* **Groups** - By default, it will only change the matching messages.  
  * **other** - This is the default group for those without custom settings. You should not remove it.  
    * **Enter** - The old enter messages. Support multiple lines and if you set the message to "[]", it will force to reset every messages in that group.  
    * **Leave** - The old leave messages.  
  * **default** - You can custom messages for difference groups.  
***