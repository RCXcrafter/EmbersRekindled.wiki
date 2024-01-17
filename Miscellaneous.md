# Item Predicates
`embers:augment`  
This predicate matches if the item has at least the specified level of the specified augment. This is used by the superheater loot modifier which autosmelts anything that matches the predicate.  
### Parameters:  
* `augment` (string) id of the augment
* `level` (integer) level of the augment (optional, default: 1)

### Example:
```
{
  "type": "embers:superheater",
  "conditions": [
    {
      "condition": "minecraft:match_tool",
      "predicate": {
        "type": "embers:augment",
        "augment": "embers:superheater",
        "level": 1
      }
    }
  ]
}
```
