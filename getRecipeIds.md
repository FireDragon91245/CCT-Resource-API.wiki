# getRecipeIds

signature:
```lua
getRecipeIds(
    containsFilter: str | filter: table {
        [recipeid: regex],
        [modid: regex]
    }
)
``` 
return: `table: str[]`  
performance impact: medium  

### examples
- returns all recipe ids that contain "stone"
```lua
getRecipeIds("stone")
```

- returns all recipe ids that contain "stone" and are from the mod "minecraft"
```lua
getRecipeIds({recipeid=".*stone.*", modid="minecraft"})
```
