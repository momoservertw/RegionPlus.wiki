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
  Max-Edit-Players:
    Limit: 100
    Interval: 3
  Auto-Check:
    Enable: false
    Delay: 20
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
  Permissions:
    Remove-No-Perms: true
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