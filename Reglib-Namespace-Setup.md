## Summary
|Jump To Section|
|:-:|
|[[Advancement Setup\|Reglib-Namespace-Setup#advancement-setup]]|
|[[Dialog Setup\|Reglib-Namespace-Setup#dialog-setup]]|
|[[Function Setup\|Reglib-Namespace-Setup#function-setup]]|
|[[Tag Setup\|Reglib-Namespace-Setup#tag-setup]]|

Reg's Library has a system to check if a datapack is loaded without it, so it can inform the player(s) online to install it.
<br>Modded versions of projects using Reg's Library do this differently--in that, they actually don't do it. Modded launchers already have a dependency system for ensuring players have the correct mods for other mods installed, meaning Reg's Library doesn't need to do it.
<br>For that reason, a section of this tutorial is split into 2 sections: one for Vanilla clients, and one for Modded ones. That includes datapacks in modded environments (AKA a datapack turned into a `.jar` file!). Mostly everything else is the same for both environments.

If you're not really in the mood to learn *how* all this works, there are 2 downloads here for an empty datapack you can use. Just skim through this doc and change the data you need to change for your pack.

Vanilla Datapack: teehee
<br>Modded Datapack: giggle

The modded datapack is also a `.zip`: if you want to convert it into `.jar`, follow the tutorial for doing so here.
***

The first step to preparing your datapack to use Reg's Library is to add a `reglib` subfolder to your datapack. The same place you would have a `minecraft` namespace, or a namespace for your pack.

The `reglib` subfolder is comprised of 4 folders: Advancement, Dialog, Function, and Tags. The file structure looks like this:

<img width="607" height="186" alt="image" src="https://github.com/user-attachments/assets/c7b4d0ed-c9c6-483b-aa32-b15e884baa77" />

### Advancement Setup
The `advancement` subfolder has only 2 files in it. The first is called `pack_error` and is used in vanilla environments to inform players that the library isn't installed. Obviously it wouldn't be used if the pack IS installed, nor would it appear in modded clients because of the reason mentioned above, but it's there for edge cases.
<br>The second is for displaying your datapack on the Advancements screen (so players can easily know what's on the server). It's named after your pack's namespace.

For each of these, create the files yourself and copy and paste the appropriate data into them.
#### `pack_error.json`
```json
{
  "criteria": {
    "pack_not_loaded": {
      "trigger": "minecraft:impossible"
    }
  },
  "rewards": {
    "function": "reglib:pack_error"
  }
}
```

#### `(namespace).json`
For this one, copy your pack's ROOT advancement data and paste it here. It's basically an identical copy, just in a different advancement tab.

The entire purpose of this advancement is just having something players can look at to easily tell which datapacks are installed. It's not so they can see which of them use Reg's Library, but rather that Reg's Library makes it easy to see what's in the world.

>[!NOTE]
>If your datapack doesn't have a root advancement, use advancements at all, or have any that players can see, copy-paste the example provided here and change the text in (brackets) to your own pack's information.<br>Also change the `"id"` item to something fitting your datapack. `minecraft:item_model` can help greatly with this!<br>For instance, if your datapack adds new weapons, change the item to a sword and give it the `minecraft:item_model` component of one of your swords.
```json
{
  "parent": "reglib:root",
  "display": {
    "icon": {
      "id": "firework_star"
    },
    "title": "(Your datapack's name)",
    "description": "(A short description)",
    "show_toast": false,
    "announce_to_chat": false
  },
  "criteria": {
    "installed (namespace)": {
      "trigger": "minecraft:tick"
    }
  }
}
```
### Dialog Setup
Like `advancement`, the `dialog` folder is simple. It just has one file, `pack_error.json`. This is triggered when the library is missing.
<br>As mentioned above, this doesn't matter if it's a modded environment but it's good to have it anyway just in case.
<br>You don't change this one, just copy it exactly. Every project that uses Reg's Library will need this to be identical.
#### `pack_error.json`
```json
{
  "type": "minecraft:confirmation",
  "title": "HEY!!!!",
  "body": [
    {
      "type": "minecraft:plain_message",
      "contents": [
        "Reg's Library is ",
        {
          "text": "NOT INSTALLED!!!!",
          "color": "red"
        }
      ]
    },
    {
      "type": "minecraft:plain_message",
      "contents": "One or more of the datapacks on this world/server require Reg's Library to be enabled."
    },
    {
      "type": "minecraft:plain_message",
      "contents": "Please ensure it is installed/enabled on this server!! Pretty please!! Or stuff won't work!!!!"
    },
    {
      "type": "minecraft:plain_message",
      "contents": "Also make sure the RIGHT version is enabled for your current Minecraft version!! Thank you!!!"
    },
    {
      "type": "minecraft:plain_message",
      "contents": "(If Reg's Library IS installed, and I'm hallucinating it being gone, could you please exit and re-enter your world? Sorry :<)"
    }
  ],
  "can_close_with_escape": false,
  "pause": false,
  "yes": {
    "label": {
      "text": "Download Page (pls click me)",
      "color": "green"
    },
    "action": {
      "type": "minecraft:open_url",
      "url": "https://modrinth.com/datapack/reg-library/versions"
    }
  },
  "no": {
    "label": "I'm not pressed about it",
    "tooltip": "aw :("
  }
}
```
### Function Setup
The functions are where most of the smart stuff happens, and there's only 2 of them.

#### `check_for_error.json`
This file checks to see if the `reglib.loaded` score has been edited at all, and if it hasn't, sets it to -1.
<br>If it's set to -1, it runs the earlier `pack_error` advancement, which then triggers the `pack_error` dialog screen.

It then resets the score so it can be re-checked upon datapack/world reload.
```mcfunction
# Checks for pack errors. Only runs if Reg's Library is not detected, then resets itself to check again if pack is reloaded/world is reloaded.

execute unless score world reglib.loaded matches -1.. run scoreboard players set world reglib.loaded -1
execute if score world reglib.loaded matches -1 run advancement grant @a[advancements={reglib:pack_error=false}] only reglib:pack_error
advancement revoke @a[advancements={reglib:pack_error=true}] only reglib:pack_error
scoreboard players reset world reglib.loaded
```
#### `pack_error.json`
Like the other `pack_error` files, this only triggers on library load failure. This is also the one that changes depending on the environment. 

Vanilla ones look like this:
```mcfunction
# Runs if Reg's Library is not detected. Even if this pack doesn't use any features of it, this still triggers if the pack isn't detected.
# If this is your pack and you *don't* want this check happening because you don't need to use Reg's Library... well uh... don't use this sample pack...?

dialog show @s reglib:pack_error
```
and modded ones look like this.
```mcfunction
# Would normally run if Reg's Library is not detected, but the modded version provides better ways of checking if the pack is loaded, meaning this file isn't required.
# Because it would actually be more work to remove all the checking functions and whatnot, this file is intentionally left empty.
```
As explained in the modded file comments, it would be more work to remove all the checking data in the event of a false negative. But *not* having the file could also cause issues, so we add the file and just leave it empty with some comments.
### Tag Setup
Lastly, we need to add 2 function tags. A Function Tag is like other tags, it groups together functions so calling the tag will call every tag in it at once. That's actually how `minecraft:tick` and `minecraft:load` works for letting datapackers access those functions.

First, create a new `function` tag folder inside the `tags` folder. Inside of that `tags/function` subfolder, we then add our files.
#### `all_good.json`
If everything has loaded correctly, Reg's Library will call this function tag. It will then trigger your pack's namespace `all_good` file.
<br>Remember to change `(namespace)` to your pack's one.
>[!CAUTION]
>It is VERY important that you DO NOT change the `"replace": false` in either tag file! That will overwrite all packs loaded under yours, breaking them.<br>If you accidentally do, you should expect a lot of confusing bug reports about broken pack compatibilities...
```json
{
  "replace": false,
  "values": [
    "(namespace):reglib/all_good"
  ]
}
```
#### `roll_call.json`
Works exactly like `all_good.json`. When everything works, it calls this tag, calling your file.
```json
{
  "replace": false,
  "values": [
    "(namespace):reglib/roll_call"
  ]
}
```

Once everything is set up correctly, you can move onto the next step.
<br>[[Adding Functions]]