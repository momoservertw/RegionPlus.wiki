**Index:**  
- [Commands](#Commands)
- [Permissions](#Permissions)
- [Residence Flags](#Residence-Flags)
***
# Commands
＊<>: necessary, []: optional  

Command | Description | Arguments | Permission
--- | --- | --- | --- |
/regionplus \| rgp | Displays main command menu. |
/regionplus help | To show command menu. |
/regionplus reload | Reloads all configuration files and caches any new data. | | regionplus.command.reload
/regionplus version | Check the plugin version and updates. | | regionplus.command.version
/regionplus points | Check the points you can use. | | regionplus.command.points
/regionplus points \[player\] | Check the points he can use. | | regionplus.command.points.other
/regionplus pointslevel promote \<player\> \[level\] | To promote the points level for a player. | | regionplus.command.points.promote
/regionplus pointslevel demote \<player\> \[level\] | To demote the points level for a player. | | regionplus.command.points.demote
/regionplus residence returnignorey | Return the money difference if you changed the option "IgnoreY" in Residence config. | | regionplus.command.residence.returnignorey
/regionplus residence updateflags| Resetting all old residences' missing flags or adding new one. | | regionplus.command.residence.updateflags
/regionplus residence updatemessages | Resetting all old residences' enter/leave messages to new format. | | regionplus.command.residence.updatemessages
******
## Permissions
Permission node | Description
--- | ---
regionplus.* | Allows use all plugin feature and bypass any clean.
regionplus.command.* | Allows use all [commands](https://github.com/momoservertw/RegionPlus/wiki/Commands).  
regionplus.command.reload | Allows use the command - [/regionplus reload](https://github.com/momoservertw/RegionPlus/wiki/Commands#regionplus-reload)  
regionplus.command.version | Allows use the command - [/regionplus version](https://github.com/momoservertw/RegionPlus/wiki/Commands#regionplus-version)  
regionplus.command.points | Allows use the command - [/regionplus points](https://github.com/momoservertw/RegionPlus/wiki/Commands#regionplus-points-limit) 
regionplus.command.points.other | Allows use the command - [/regionplus points [player]](https://github.com/momoservertw/RegionPlus/wiki/Commands#regionplus-points-limit-player) 
regionplus.command.flagsedit| Allows use the command - [/regionplus flagsedit](https://github.com/momoservertw/RegionPlus/wiki/Commands#regionplus-flagsedit)  
regionplus.command.messageedit| Allows use the command - [/regionplus messageedit](https://github.com/momoservertw/RegionPlus/wiki/Commands#regionplus-messageedit)  
regionplus.bypass.* | Allows player to bypass all features.
regionplus.bypass.points.limit | Allows player to bypass the limit of points.  
regionplus.bypass.visitor.* | Allows player to bypass all worlds of visitor limits.     
regionplus.bypass.visitor.WORLD | Allows player to bypass the world of visitor limits.  
regionplus.bypass.visitor.* | Allows player to bypass all worlds of visitor limits.     
regionplus.bypass.flagsedit | Allows player to bypass the residence flags editor.  
regionplus.bypass.messageedit | Allows player to bypass the residence message editor.  
regionplus.points.group.*| Sets player's points group to highest one.  
regionplus.points.group.GROUP| Sets player's points group.  

***
## Residence Flags
This feature needs [Residence](https://www.spigotmc.org/resources/residence-1-7-10-up-to-1-15.11480/).  

Custom Flags | Description
--- | ---
none | none
***