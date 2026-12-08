## Summary

Reg's Library uses a custom system for spawning in Datapack items. I haven't named it because I can't think of anything but it's pretty unique.

This system allows players to use 1 dialog screen to access the namespace and item id of ANY datapack item, assuming that item has an Item ID to be checked.
<br>If you wish to use this library and system for your pack, you may have to go through all your custom items and provide them with an Item ID that follows the Reg's Library system.

### File Structure
The first step is to create a new `give_item` folder inside of your namespace's `function` folder. It would look like this:

<img width="787" height="306" alt="image" src="https://github.com/user-attachments/assets/5f69b718-bccc-49d1-bf12-91dea8c3c41b" />

(This example is from my *Super Simple Currency* datapack, hence the random files.)

Inside of `give_item`, you'll need to put individual `.mcfunction` files for ALL your custom items. Each file represents an item.
<br>Here is how to write one!

### Creating a `give_item` File
This is an example of a file in this folder. It comes from Reg's Library itself, actually.
```mcfunction
# An example for the give_item system. Gives the player a diamond named "Free Diamond" with the lore "...because you're awesome".
# To add your own item entry to your datapack's give_item folder, copy this file, then replace the example data here. Don't touch the text with "$" on it.
# $give $(player) (example /give command data) $(count)

# This is the actual command that runs when this function is activated.

$give $(player) minecraft:diamond[minecraft:item_name="Free Diamond",minecraft:lore=[{text:"...because you're awesome",color:gray,italic:false}]] $(count)
```
It works because each file is a Macro Function, which is a special function that can pass in data on the fly, provided by the player (or whatever is running it).

The important part is the text in brackets, which is the data getting passed in. The command players would run is:
<br>`/function (namespace):give_item/(item_id) {player:(player),count:1}`.

The command provides `(player)` and `(count)`, which is passed into the function. The function already has the actual item data (which YOU provide), which completes the `/give` command, giving the player(s) the item(s).
<br>This is why you don't need to change any of the text with `$` in front of it, that's provided on command usage. Here's what you need to do!


*Step 1*
<br>If your custom item is obtained from a crafting recipe, you can easily convert it into a `/give` result using [Misode's Generator](https://misode.github.io/convert/recipe-output-to-give-command).
<br>Copy-Paste your entire recipe into the left field, and it'll spit out that data as `/give` text on the right.

Let's take this example recipe:
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "CCC",
    " S ",
    " S "
  ],
  "key": {
    "C": "copper_block",
    "S": "stick"
  },
  "result": {
    "id": "minecraft:copper_pickaxe",
    "components": {
      "minecraft:attribute_modifiers": [
        {
          "type": "minecraft:mining_efficiency",
          "id": "test:hardened_copper",
          "amount": 2,
          "operation": "add_value",
          "slot": "mainhand"
        }
      ],
      "minecraft:max_damage": 400,
      "minecraft:item_name": "Hardened Copper Pickaxe"
    }
  }
}
```
and plug it into the generator.

<img width="1186" height="826" alt="image" src="https://github.com/user-attachments/assets/3af736a6-8f38-4e4a-8f40-337b6327ae88" />

That gives us this:
```mcfunction
give @s minecraft:copper_pickaxe[minecraft:attribute_modifiers=[{type:"minecraft:mining_efficiency",id:"test:hardened_copper",amount:2,operation:"add_value",slot:"mainhand"}],minecraft:max_damage=400,minecraft:item_name="Hardened Copper Pickaxe"]
```
From here, we need to trim off `give @s` as our function already adds it. We're left with:
```
minecraft:copper_pickaxe[minecraft:attribute_modifiers=[{type:"minecraft:mining_efficiency",id:"test:hardened_copper",amount:2,operation:"add_value",slot:"mainhand"}],minecraft:max_damage=400,minecraft:item_name="Hardened Copper Pickaxe"]
```