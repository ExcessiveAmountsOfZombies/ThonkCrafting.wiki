A Bukkit/Spigot/Paper plugin for creating and editing recipes using the internals of the game to replicate that lovely JSON experience.

What this means is that ThonkCrafting aims to give a data pack like experience when it comes to recipes without actually using a datapack. This might mean that you can just drop any datapack recipes into the plugin folder and have them work with ThonkCrafting out of the box with no conversions needed.

When you first run the plugin a config file and a recipes folder will be created.

![Recipe folder](https://i.imgur.com/qPNPn2O.png)

Inside of the recipe folder is where you can think of it like a datapack. Each folder you create inside of the recipes folder you can think of the beginning of a namespace. If you create a folder named `minecraft` and then a json file created `acacia_boat` you will effectively overwrite the default acacia boat recipe in the game.

If you look at the contents of the [https://minecraft.gamepedia.com/Data_Pack#Contents](data pack) you can see that it requires a `namespace` then a recipes folder and then your `recipe.json`. In ThonkCrafting it's recipes folder, `namespace`, `recipe.json` This might also mean that you can override recipes from other plugins assuming you know the namespace they used and the name of the recipe they used too.

