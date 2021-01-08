Prevent players activating outside a border like visitors.
> Bypass permission: regionplus.bypass.visitor
***
**Index:**  
- [Settings](#Settings)
- [Location](#Location)
***
## Settings
```
Visitor:
  Enable: false
  Settings:
    Residence:
      Enable: true
      Bypass: true
      Allow-Create: false
      Allow-Get: false
    Use-Item:
      Enable: true
      Message: true
      Allow-Consume: true
      Allow-Bucket: false
      Allow-Fishing: false
      Allow-Projectile: false
      Allow-ItemJoin: true
    Interact-Block:
      Enable: true
      Message: true
      Allow-Use: false
      Allow-Container: false
    Interact-Entity:
      Enable: true
      Message: true
      Allow-NPC: true
    Damage-Entity:
      Enable: true
      Message: true
      Allow-Player: true
    Drop-Item:
      Enable: true
      Message: true
    Pickup-Item:
      Enable: true
      Message: false
    Death-Drop:
      Message: true
      Enable: true
```
* **Residence**
  * **Bypass** - Allow visitor to do anything in the residences.
  * **Allow-Create** - Allow visitor to create a new Residence.
  * **Allow-Get**- Allow visitor to get a Residence from other players.
* **Use-Items**
  * **Enable** - Prevent visitors to use items.
  * **Message** - Sending disallow message to Visitor.
  * **Allow-Consume** - Allow eat foods or drink potion.
  * **Allow-Bucket** - Allow bucket and place water or lava.
  * **Allow-Projectile** - Allow visitor to use bow or potion.
  * **Allow-Fishing** -Allow fishing
  * **Allow-ItemJoin** - Allow visitor to use [ItemJoin](https://www.spigotmc.org/resources/itemjoin.12661/)'s custom items. Need plugin: 
* **Interact-Blocks**
  * **Enable** - Prevent visitors to click blocks.
  * **Allow-Use** - Allow visitor to interact the Blocks like doors.
  * **Allow-Container** - Allow visitor to interact the Blocks like chests.
* **Interact-Entities**
  * **Enable** - Prevent visitors to right click entities. 
  * **Allow-NPC** - Allow visitors to right click npc.
* **Damage-Entities**
  * **Enable** - Prevent visitors to damage entities.
  * **Allow-Player** - Allow visitor to damage other player.
* **Drop-Items**
  * **Enable** - Prevent visitors to drop items.
* **Pickup-Items**
  * **Enable** - Prevent visitors to pickup items.
    # Prevent visitor dropping items when they died.
* **Death-Drop**
  * **Enable** - Prevent visitor dropping items when they died.
***
## Location
```
Location:
  - VisitorWorlds
```
* **Location** - To specify areas or worlds. More information: [Location](https://github.com/momoservertw/CorePlus/wiki/Location).
***