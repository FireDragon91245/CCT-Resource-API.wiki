# getBlockIds

signature:
```lua
getBlockIds(
    containsFilter: str | filter: table {
        [blockid: regex],
        [modid: regex]
    }
)
``` 
return: `table: str[]`  
performance impact: medium  

### examples
- returns all block ids that contain "ore"
```lua
getBlockIds("ore")
```

- returns all block ids that contain "ore" and are from the mod "minecraft"
```lua
getBlockIds({blockid=".*ore.*", modid="minecraft"})
```
