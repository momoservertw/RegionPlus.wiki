Edit the residence old flags.
> Bypass permission: regionplus.bypass.flagedit
***
**Index:**  
- [Flag-Editor](#Flag-Editor)
***
## Flag-Editor
```
Flag-Editor:
  Enable: false
  Auto-Check:
    Enable: false
    Delay: 20
  Default:
    Update: true
    Remove-No-Perms: true
  Permissions:
    Remove-No-Perms: true
```
* **Auto-Check** - Automatic check the flags when the server is starting.
* **Default**
  * **Update** - Add the flag that default setting does exist but the residence doesn't exist.  
  * **Remove-No-Perms** - Remove the flag that default setting doesn't exist and the residence owner doesn't have permission to change.  
* **Permissions**
  * **Remove-No-Perms** - Remove the flag that the residence owner doesn't have permission to change.
***