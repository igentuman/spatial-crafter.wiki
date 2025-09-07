1. Build your structure and save it to nbt file with structure block
[HOW TO](https://www.youtube.com/watch?v=_s6BdUd7uYU)

DO NOT USE VOID BLOCKS IN YOUR STRUCTURE

2. Create a datapack

3. Structure file location: data/spatialcrafter/spatial_structures/my_example_structure.nbt

4. Create a recipe under location: data/spatialcrafter/recipes/spatial_crafting/my_example_recipe.json


```
{  
  "type": "spatialcrafter:spatial_crafting",
  "multiblock": "spatialcrafter:spatial_structures/my_example_structure.nbt",
  "processing_time": 200, (how long it takes to process in ticks)
  "energy_consumption": 1000, (how much energy required for recipe)
  "outputs": [  (set of outut items. 5 items maximum)
    {
      "item": "minecraft:diamond",
      "count": 8
    },
    {
      "item": "minecraft:stick",
      "count": 2
    }
  ]
}
```

Additionally you can add translation for structure name in your resource pack:

assets/spatialcrafter/lang/en_us.json

`"mbtool.structure.my_example_structure": "My Example Structure"`