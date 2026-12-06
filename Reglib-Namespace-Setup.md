## Summary
[[Advancement Setup|Regib-Namespace-Setup#Advancement-Setup]]

Reg's Library has a system to check if a datapack is loaded without it, so it can inform the player(s) online to install it.
<br>Modded versions of projects using Reg's Library do this differently--in that, they actually don't do it. Modded launchers already have a dependency system for ensuring players have the correct mods for other mods installed, meaning Reg's Library doesn't need to do it.
<br>For that reason, a section of this tutorial is split into 2 sections: one for Vanilla clients, and one for Modded ones. That includes datapacks in modded environments (AKA a datapack turned into a `.jar` file!). Mostly everything else is the same for both environments.

If you're not really in the mood to learn *how* all this works, there are 2 downloads here for an empty datapack you can use. Just skim through this doc and change the data you need to change for your pack.
<br>The modded datapack is also a `.zip`: if you want to convert it into `.jar`, follow the tutorial for doing so here.

Vanilla Datapack: teehee
Modded Datapack: giggle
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
#### `pack_error.json`