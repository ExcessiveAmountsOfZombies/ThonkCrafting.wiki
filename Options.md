Options are one way you can customize your recipes. There are currently two option standards for recipes but more may be added in the future.


# Test Options 
These options are "tests" to determine if the user can craft the recipe. If any of the tests fail the user will not be able to craft the recipe and will give you them a failing message telling them which test was failed.

The currently implemented tests are

* Biome,
* Permission,
* and World checks.

In the future there will be a cooldown test so you can have cooldowns for when that recipe can be crafted again.

# Success Options
These options are called when the user has successfully crafted the item and you want something to trigger based on that.

Currently implemented success options are

* Potion effects
* and sound playing

In the future there will be

* Command execution
* Message sending
* particle summoning

## Test Options JSON
This is an example recipe for adding options to thonkcrafting serialized recipes. This will not work if you use the default minecraft recipe serializers

```json
{
  "type": "thonkcrafting:shaped_recipe",
  "comment_ignore": " ^ Is our recipe serializer, minecraft: based serializers don't have options.",
  "group": "boat",
  "pattern": [
    "000",
    "000",
    "000"
  ],
  "key": {
    "0": {
      "item": "minecraft:acacia_planks"
    }
  },
  "comment_ignore": "below is our options array, you'd add one of the arrays with as many test objects as you want in the array
  "options": [
    {
      "type": "thonkcrafting:world_check",
      "comment_ignore": "^ the type of test we will perform",
      "fail-message": "I failed",
      "comment_ignore": "^ The message that will be sent to the player if it fails",
      "world-to-check": "world",
      "comment_ignore": "which world we'd like to make sure the player is in"
    },
    {
      "type": "thonkcrafting:permission_check",
      "fail-message": "You do not have permission to do this.",
      "permission": "you.permission"
    }
  ],
  "result": {
    "item": "minecraft:acacia_boat"
  }
}`
