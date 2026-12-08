## Summary

Reg's Library uses a custom system for spawning in Datapack items. I haven't named it because I can't think of anything but it's pretty unique.
<br>This system allows players to use 1 dialog screen to access the namespace and item id of ANY datapack item.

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

The command provides `(player)` and `(count)`, which is passed into the function. The function already has the actual item data (which YOU provide), which completes the `/give` command, giving the player(s) the item(s). `(namespace)` and `(item_id)` are provided by the namespace of the folder `give_item` is in, and from the name of the `.mcfunction` file itself.
<br>This is why you don't need to change any of the text with `$` in front of it, that's provided on command usage. Here's what you need to do!
***
If you already have the item in `/give` format, hold onto that and skip the explanation here.

If your custom item is obtained from a crafting recipe, you can easily convert it into a `/give` result using [Misode's Generator](https://misode.github.io/convert/recipe-output-to-give-command).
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

That gives us this:
```mcfunction
give @s minecraft:copper_pickaxe[minecraft:attribute_modifiers=[{type:"minecraft:mining_efficiency",id:"test:hardened_copper",amount:2,operation:"add_value",slot:"mainhand"}],minecraft:max_damage=400,minecraft:item_name="Hardened Copper Pickaxe"]
```
From here, we need to trim off `give @s` as our function already adds it. We're left with:
```
minecraft:copper_pickaxe[minecraft:attribute_modifiers=[{type:"minecraft:mining_efficiency",id:"test:hardened_copper",amount:2,operation:"add_value",slot:"mainhand"}],minecraft:max_damage=400,minecraft:item_name="Hardened Copper Pickaxe"]
```
Plug that into our `give_item` function, and this is what you'd have.
<br>If you already had an item in `/give` format, this is where you'd paste it:
```mcfunction
$give $(player) minecraft:copper_pickaxe[minecraft:attribute_modifiers=[{type:"minecraft:mining_efficiency",id:"test:hardened_copper",amount:2,operation:"add_value",slot:"mainhand"}],minecraft:max_damage=400,minecraft:item_name="Hardened Copper Pickaxe"] $(count)
```
Players can then run this to get this item, and they can provide in an amount of the item to give themselves as well as which players to give it to.
<br>It looks complex but explaining it is. Actually making the item files is easy!

Now copy this process for all your items that you want to be in the system. This is an example also from *Super Simple Currency*:

<img width="777" height="471" alt="image" src="https://github.com/user-attachments/assets/b80c11f8-1b53-4831-921b-08c33e899086" />

This folder will fill over time as you add more items to your datapack, so don't worry about it being huge.

Players can now run `/function reglib:_give_item` to open up the dialog screen, and insert your pack's namespace and item id to get your item!

>[!WARNING]
>Don't forget to update your files whenever you update your items! If you don't, players may experience confusion or bugs from your pack having broken items.
***
One benefit of this system is that you can give players your own custom items using other functions. Here's an example:
<br>Say you have a "meter" in your datapack that fills when players eat an Apple, capping out at 8 Apples eaten. You have a scoreboard checking their apple-eating progress, and an advancement checking if they've hit "8" points of that score. You want to give players an item when they fill this meter, and then reset the advancement.

You sadly can't reward them with the `give_item` function of the item you want to give them, because the advancement can't pass in the argument data needed to run it (the `player` and `count`). Instead, tell the advancement to run a different function which could look like this:
```mcfunction
# Triggers when a player earns the advancement for eating 8 Apples.
function apple_rewards:give_item/apple_medal {player:"@s",count:1}
advancement revoke @s only apple_rewards:apple_tracker
scoreboard players set @s apple_tracker 0
```
In this example, we have our advancement, `apple_tracker`. It's in our datapack with the namespace `apple_rewards`.
<br>This namespace has a custom item, `apple_medal`, which is given to players. The advancement automatically runs as the player earning it, so we can set the `player` argument to `"@s"` since that'll be given to the same person.

Since we've successfully rewarded the player for getting the advancement, we may want to revoke the advancement and reset their score so they can obtain it again later. 
<br>Unless, of course, you only want players to get 1 of this item the first time they do it. Then you can just not take the advancement or score. It's up to you, this is just an example of a situation where you would give a player a custom item!


Hopefully all of this explains how this system works and how to set it up for yourself. If you look through my projects, you'll see I already use this system for myself (in fact, Reg's More Foods has been using it long before I made it a library thing). Please send me a message if you have questions!