# List of classes
- [MCRecipe](#MCRecipe)
 - [MCRecipeShaped](#MCRecipeShaped)
- [MCItem](#MCItem)


# Recipe
## Overview
This class represent a single recipe for an [Item](#Item)

## Build Methods
| Method | Description |
|--------|-------------|
|`Recipe.build(File json)`|Returns the `Recipe` of the MC JSON file|
|`Recipe.build(File[] jsons)`|Returns `List<Recipe>` of the JSON files|
|`Recipe.build(File json, ObjectMapper om)`|Same as `Recipe.build(File json)`|

## Attributes
### Type
Has 21 possible values listed [here](https://minecraft.fandom.com/wiki/Recipe#List_of_recipe_types)



## Item
The output item from the Recipe

## Count
The count of `Item` from the output of the Recipe

## MCRecipeShaped
This is a subclass for [MCRecipes](#MCRecipes) which is for recipes that are `minecraft:crafting_shaped`

### Attributes
#### Pattern
The pattern of the Recipe

#### Keys
The Item of each symbol in the `Pattern`

---
# Item
## Overview
This class represents the output of a [MCRecipe](#MCRecipe) and ~~Despite the name~~ a Block or Item in Minecraft

## Attributes
### Name