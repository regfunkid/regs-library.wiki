## Summary
There are a few functions that need to go inside YOUR pack's namespace, but under a `reglib` subfolder. This is because Reg's Library uses Function Tags to search for your namespace, and then for the `reglib` folder with a specific function name. 
<br>It does this for every pack installed that uses Reg's Library to check them all at once.

Don't worry, it's really easy to set up.

### Step 1
First, either open or create a `function` folder. If you're confused, it would look like this file structure:

<img width="772" height="292" alt="image" src="https://github.com/user-attachments/assets/65ba0d9b-0b4c-4b84-82a6-89076030557b" />

Inside of `function`, create a new `reglib` subfolder. Inside of that is where the following files go!

### Function Setup
#### `all_good.json`
Runs when everything goes ok. Hey look, that's what it says in the file too! :)
<br> It adds one point to the `world` scoreboard (a dummy player representing the world loaded) so Reg's Library can add everything up and display the number of loaded packs correctly. So don't change this, please!
```mcfunction
# Runs if everything runs ok!
# :)

scoreboard players add world reglib.loaded 1
```
#### `roll_call.json`
This one is unique, because Reg's Library will read this and display it in chat.
<br>For this one, change the (Pack Name) area to the full name of your datapack, NOT the namespace. (For example, Reg's More Foods is written exactly like that.)

If you wish, you can also provide the current version of your project. If you don't know what that is or know how to do that, you can remove that text.

Lastly, you'll need to provide a link to your project. Wherever you want people to download it from, put the URL there.

>[!WARNING]
>Double check your URL to make sure it correctly links people to your datapack! A broken link is worse than no link.<br>If need be, you can link them to the homepage of the datapack, though I personally link the exact page of the version players are using.
```mcfunction
# Announces the name of the datapack (optionally with its current version), and adds a link to its page if the text is clicked.
# :)

tellraw @a {text:"- (Pack Name) (Version)",color:"blue",click_event:{action:"open_url",url:"(URL)"}}
```

And that's it! If you followed the instructions in [[Reglib Namespace Setup]], your pack should be ready for testing.
<br>You can do this easily by running your datapack in a world. If the dialog screen pops up, that means it's detecting things correctly.
<br>Then, add Reg's Library to the world. If everything is working right, no dialog screen should pop up, and it should display the loaded packs in chat!
>[!NOTE]
>Depending on the order of packs loaded, the Pack Error dialog screen may appear even if Reg's Library is installed. If that's the case, rejoin the world and that should fix the issue.<br>Modded environments may encounter this issue if you are creating a new world and loading it for the first time, but just rejoin and you should be set.