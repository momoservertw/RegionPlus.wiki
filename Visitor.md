Prevent general players build or kill entities outside the border.
> Bypass permission: regionplus.bypass.visitor.WORLD
***
**Index:**  
- [Settings](#Settings)
- [Groups](#Groups)
***
## Settings
```
Settings:
  Ignore:
     Has-Residence-Permissions: true
  Prevent:
    Create-Residence:
      Enable: true
      Message: true
    Use-Items:
      Enable: true
      Message: true
      Allow-Consume: true
      Allow-Bucket: false
      Allow-Projectile: false
      Allow-Fishing: false
      Allow-ItemJoin: true
    Interact-Blocks:
      Enable: true
      Message: true
      Allow-Use: false
      Allow-Container: false
    Interact-Entities:
      Enable: true
      Message: true
      Allow-NPC: true
    Damage-Entities:
      Enable: true
      Message: true
      Allow-Player: true
    Drop-Items:
      Enable: true
      Message: true
    Pickup-Items:
      Enable: true
      Message: true
```
* **Ignore**
  * **Has-Residence-Permissions** - Visitors can build or damage entities in a residence which they has permissions.
* **Prevent** 
  * **Create-Residence**
    * **Enable** - Prevent visitors to create residences.
    * **Message** - Send message when cancel the event.
  * **Use-Items**
    * **Enable** - Prevent visitors to use items.
    * **Allow-Consume** - Allows eat foods or drink potion.
    * **Allow-Bucket** - Allows bucket and place water or lava.
    * **Allow-Projectile** - Allows shoot arrows or throw potions.
    * **Allow-Fishing** -Allows fishing
    * **Allow-ItemJoin** - Allows use custom items. Need plugin: [ItemJoin](https://www.spigotmc.org/resources/itemjoin.12661/)
  * **Interact-Blocks**
    * **Enable** - Prevent visitors to click blocks.
    * **Allow-Use** - Allow visitors to use some blocks like doors.
    * **Allow-Container** - Allow visitors to open containers like chest.
  * **Interact-Entities**
    * **Enable** - Prevent visitors to right click entities. 
    * **Allow-NPC** - Allow visitors to right click npc.
  * **Damage-Entities**
    * **Enable** - Prevent visitors to damage entities.
    * **Allow-Player** - Allow visitors to damage other players.
  * **Drop-Items**
    * **Enable** - Prevent visitors to drop items.
  * **Pickup-Items**
    * **Enable** - Prevent visitors to pickup items.
***
## Groups
```
OldWorld:
  Enable: false
  Priority: 1
  Prevent:
    Create-Residence:
      Enable: true
  Location:
    Normal:
      Worlds:
        - world
      Area:
        "!R": 10000
```
**【Necessary】**
* **OldWorld** - The name of this group.
* **Location** - Specifying the spawn locations. More information: [Location](https://github.com/momoservertw/RegionPlus/wiki/Location) 
 
**【Optional】**  
* **Create-Residence** - The custom options for this group. More options are in [Settings](https://github.com/momoservertw/RegionPlus/wiki/Visitor#Setting).
* **Priority** - The priority for checking the same world. The highest group will be selected first. Default is "0".  
***