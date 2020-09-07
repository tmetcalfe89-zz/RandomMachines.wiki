Right-click to add ingredients to the jar. Attach a lid to the top to begin the recipe. The lid will tilt when the recipe is finished.

## Syntax

All fields are required unless noted.

```
"type": "jar",
"fluidInput": FluidInput,
"itemInput": ItemInput,
"fluidOutput": FluidOutput,
"itemOutput": ItemOutput,
"duration": int
```

* type: "jar"
    * Type must be set to "jar" for the entry to describe a jar recipe.
* fluidInput: [[FluidInput]]
    * The fluid input required for this recipe.
    * Either this or `itemInput` is required for a valid recipe.
* itemInput: [[ItemInput]]
    * The item input required for this recipe.
    * Either this or `fluidInput` is required for a valid recipe.
* fluidOutput: [[FluidOutput]]
    * The fluid output given by this recipe.
    * Either this or `itemOutput` is required for a valid recipe.
* itemOutput: [[ItemOutput]]
    * The item output given by this recipe.
    * Either this or `fluidOutput` is required for a valid recipe.
* duration: int
    * The number of ticks required to complete processing the recipe.
    * Optional: Defaults to 200 (the same as a single furnace).

## Example

```
{
  "type": "jar",
  "fluidInput": {
    "name": "water",
    "amount": 1000
  },
  "itemInput": {
    "name": "minecraft:stick",
    "amount": 32
  },
  "fluidOutput": {
    "name": "lava",
    "amount": 1000
  },
  "itemOutput": {
    "name": "minecraft:diamond",
    "amount": 1
  }
}
```

This will turn 32 sticks and a bucket of water into a bucket of lava and a diamond.