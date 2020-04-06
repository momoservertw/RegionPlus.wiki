Changing all old residence flag to new one.  
> Bypass permission: regionplus.bypass.flagedit
***
**Index:**  
- [Residence Flag Editor](#Residence-Flag-Editor)
***
## Residence-Flag-Editor
```
Flag-Editor:
  Enable: false
  Max-Edit-Players:
    Limit: 100
    Interval: 3
  Auto-Check:
    Enable: false
    Delay: 20
  Default:
    Update: true
    Remove-No-Perms: true
  Permissions:
    Remove-No-Perms: true
```
* **Max-Edit-Players**
  * **Limit** - It will delay few seconds and restart editing flags to prevent the server restart while editing flags. Set "0" to disable this feature.  
  * **Interval** - The delay seconds of restart editing flags.
* **Auto-Check** - Automatic check the flags when the server is starting.
* **Default**
  * **Update** - Add the flag that default setting does exist but the residence doesn't exist.  
  * **Remove-No-Perms** - Remove the flag that default setting doesn't exist and the residence owner doesn't have permission to change.  
* **Permissions**
  * **Remove-No-Perms** - Remove the flag that the residence owner doesn't have permission to change.
***