Using the block size to limit players' residence size just like GriefPrevention.  
***
**Index:**  
- [Block](#Block)
***
## Block
```
Points:
  Enable: falseCheck:
  Check:
    Mode: "XZ"
    Ignore-XYZ: true
  Mode: "XZ"
  Default-Limit: 10000
    
```
* **Check**  
  * **Mode** - The checking mode of points. Support: XYZ, XZ  
  * **Ignore-XYZ** - If the residence is not infinite height, it will not be counted in limit points.  It is useful for changing residence setting "IgnoreY = false" to "IgnoreY = true".
* **Default-Limit** - The default points limit if a player doesn't have any custom permission.  
`More points permission: regionplus.points.limit.AMOUNT`
***