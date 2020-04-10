Resetting all old residences' enter / leave messages to default.  
It will be cool to show title bar when players enter residences.  
And then you will need this feature to change old messages.  
```
TitleBar Example
Enter: "&e&lEnter &f%residence %subtitle% &6&lOwner &6%owner"
Leave: "&7Left..."
```
> Bypass permission: regionplus.bypass.messageedit
***
**Index:**  
- [Residence Message Editor](#Residence-Message-Editor)
***
## Residence-Message-Editor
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