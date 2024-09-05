# getItemIds

signature:
```lua
getItemIds(
    containsFilter: str | filter: table {
        [itemid: regex],
        [modid: regex]
    }
)
```
return: `table: str[]`  
performance impact: medium

### examples  
  
  
- returns all item ids that contain "ingot"
```lua
getItemIds("ingot")
```
  
- returns all item ids that contain "ingot" and are from the mod "minecraft"
```lua
getItemIds({itemid=".*ingot.*", modid="minecraft"})
```
