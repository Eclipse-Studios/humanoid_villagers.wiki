Here you can find a in-depth guide about how to make a datapack that adds new skins, names and conversations to this project!

# First: Create a Datapack
If it is you first time creating a datapack, you can check [this](https://youtu.be/Wpnn3LTER3w) tutorial that explains how to create one for beginners, and if you talk spanish you check [my own tutorial](https://youtu.be/krh_s0ZDvV4) on the topic! But make sure to read the description as there are some things that are now outdated.

You would need to create a datapack for the minecraft version you would like this addon to be available (1.21.9+), I suggest following the following structure:

```
My Addon Datapack/
├── pack.mcmeta
└── data/
    ├── my_namespace/
    │   └── function/
    │       └── pools/
    │           ├── conversations/
    │           │   ├── 1.mcfunction
    │           │   ├── 2.mcfunction
    │           │   ├── 3.mcfunction
    │           │   ├── 4.mcfunction
    │           │   └── 5.mcfunction
    │           ├── names/
    │           │   ├── female.mcfunction
    │           │   └── male.mcfunction
    │           └── skins/
    │               ├── male/
    │               │   ├── wide.mcfunction
    │               │   └── slim.mcfunction
    │               └── female/
    │                   ├── wide.mcfunction
    │                   └── slim.mcfunction
    └── humvil/
        └── tags/
            └── function/
                └── pool/
                    ├── conversations/
                    │   ├── 1_participant.json
                    │   ├── 2_participant.json
                    │   ├── 3_participant.json
                    │   ├── 4_participant.json
                    │   └── 5_participant.json
                    ├── names/
                    │   ├── all.json
                    │   ├── male.json
                    │   └── female.json
                    └── skins/
                        ├── both/
                        │   ├── slim.json
                        │   └── wide.json
                        ├── male/
                        │   ├── both.json
                        │   ├── slim.json
                        │   └── wide.json
                        └── female/
                            ├── both.json
                            ├── slim.json
                            └── wide.json
```

> [!WARNING]  
> You need to follow the `humvil`'s namespace structure **1:1** in order for the datapack to add your changes to the pool, the `my_namespace`'s namespace structure can be whatever you want, but this structure is recommended for keeping everything organized.
> Obviously, you only need to follow the structure you need, for example, if you only want to add names you can skip creating the skins and conversation directories and files.

The folder `my_namespace` need to be named as a namespace, in other words, like an id that no other datapack *should* also use (no spaces nor caps), so think about something unique. For example, the namespace for this datapack is `humvil`, so you could for example use `humvil_mex_names` if your addon adds mexican names (you get the idea).

# Second: Add your custom content

## Adding new names:
To add new names, go to your `.mcfunction` file that will add the new names and you would need to add your new names to the `humvil:pool names` storage array as `SNBT`, this is an example:

```mcfunction
# my_namespace:pool/names/male
# Expected:
# humvil:pool names --> Array of names

# Add names to the pool:
data modify storage humvil:pool names append value '{translate:"names.foo.male.1"}'
data modify storage humvil:pool names append value '{text:"Gary"}'
```

> [!WARNING]  
> To add new names ALWAYS append to "humvil:pool names", never override its contents. If you want ONLY your custom names to appear, then first clear the array and then append to it.

You can use both plain text and `SNBT` (even with translations if you want to).

Then, to make the datapack use this new names go to the corresponding `.json` file inside the `humvil` namespace, for example, if you have added new male names go to `humvil/tags/function/pool/names/male.json`, and paste the following code:
```json
{
    "replace": false,
    "values": [
        "my_namespace:pool/names/male"
    ]
}
```
Replace:
- `my_namespace`: With the namespace you chose.
- `pool/names/male`: With the path to your `.mcfunction` file with the new names.

## Adding new skins:
To add new skins, go to your `.mcfunction` file that will add the new skins and you would need to add your new skins to the `humvil:pool skins` storage array as a path to the skin file in a resourcepack or with its profile, this is an example:

```mcfunction
# my_namespace:pool/skins/male/slim
# Expected:
# humvil:pool skins --> Array of textures

# Add skins to the pool (first using a texture file and second without):
data modify storage humvil:pool skins append value 'texture:"foo:path/to/texture/without/the/png/extension"'
data modify storage humvil:pool skins append value 'id:[I;-2095468200,-46704017,-1371613937,1122824981],properties:[{name:"textures",value:"e3RleHR1cmVzOntTS0lOOnt1cmw6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZTFmZTRiYWJkNzVjMjhkYmVhY2ExNGE5Y2I0MmQyM2NlODgzZWEzMzA5NzM4NGRlNDU2Y2Q2NjU5MTI2OGIifX19"}]'
```

> [!WARNING]  
> To add new skins ALWAYS append to "humvil:pool skins", never override its contents. If you want ONLY your custom skins to appear, then first clear the array and then append to it.

Then, to make the datapack use this new skins go to the corresponding `.json` file inside the `humvil` namespace, for example, if you have added new male slim skins go to `humvil/tags/function/pool/skins/male/slim.json`, and paste the following code:
```json
{
    "replace": false,
    "values": [
        "my_namespace:pool/skins/male/slim"
    ]
}
```
Replace:
- `my_namespace`: With the namespace you chose.
- `pool/skins/male/slim`: With the path to your `.mcfunction` file with the new skins.

## Adding new conversations:
To add new conversations, go to your `.mcfunction` file that will add the new conversations (use the corresponding file according to the number of participants a conversation can have, the minimum is 1 and the maximum is 5, both included), this is an example with just 3 participants:

```mcfunction
# my_namespace:pools/conversations/3
# @s is a player who will hear the conversation
# @n[tag=humvil.conversation.api.participant,tag=humvil.conversation.participant.1.this] ---> Participant 1
# @n[tag=humvil.conversation.api.participant,tag=humvil.conversation.participant.2.this] ---> Participant 2
# @n[tag=humvil.conversation.api.participant,tag=humvil.conversation.participant.3.this] ---> Participant 3

# Expected:
# humvil:pool conversations --> Array of conversations

# Add conversations to the pool:
data modify storage humvil:pool conversations append value [{"participant": 1,"text": "'Hello World!'"},{"participant": 2,"text": "'Bye World!'"},{"participant": 3,"text": "'I like Apples :)'"}]
data modify storage humvil:pool conversations append value [{"participant":1,"text":"{translate:'names.humvil.conversation.1.participants.3.line.1'}"},{"participant":2,"text":"{translate:'names.humvil.conversation.1.participants.3.line.2',with:[{selector:'@s'}]}"},{"participant":3,"text":"{translate:'names.humvil.conversation.1.participants.3.line.3',with:[{selector:'@n[tag=humvil.conversation.api.participant,tag=humvil.conversation.participant.2.this]'}]}"}]
data modify storage humvil:pool conversations append value [{"participant":1,"text":"{translate:'names.humvil.conversation.2.participants.3.line.1'}"},{"participant":2,"text":"{translate:'names.humvil.conversation.2.participants.3.line.2',with:[{selector:'@s'}]}"},{"participant":3,"text":"{translate:'names.humvil.conversation.2.participants.3.line.3'}"}]

# Example of a conversation layout:
# [
#         {
#             "participant": 1,
#             "text": "'Hello World!'"
#         },
#         {
#             "participant": 2,
#             "text": "'Bye World!'"
#         }
# ]
# "humvil:pool conversations": An array containing every line of the dialog
# ├── participant: Which participant will say that line
# └── text: The actual line to say
```

> [!WARNING]  
> To add new conversations ALWAYS append to "humvil:pool conversations", never override its contents. If you want ONLY your custom conversations to appear, then first clear the array and then append to it.

You can use both plain text and `SNBT` (even with translations if you want to).

Then, to make the datapack use this new conversations go to the corresponding `.json` file inside the `humvil` namespace, for example, if you have added new conversations with just 3 participants go to `humvil/tags/function/pool/conversations/3_participant.json`, and paste the following code:
```json
{
    "replace": false,
    "values": [
      "my_namespace:pools/conversations/3"
    ]
}

```
Replace:
- `my_namespace`: With the namespace you chose.
- `pools/conversations/3`: With the path to your `.mcfunction` file with the new conversations.

# Final: Upload you Addon!
You can publish your Addon in, for example, [Modrinth](https://modrinth.com/). It is recommended that all Addons follow the same name conventions so anyone can find them easier, so follow:
`[HUMVIL] <name>`

And replace `<name>` with the name of your addon, preferably naming it as what it adds. For example, if I make an Addon that adds new mexican names I would name my addon: `[HUMVIL] Mexican Names Addon`.

Obvioulsy, this is just a recommendation, you can name your Addon as whatever you want, but following this conventions is recommended as it allows for people that are looking for Addons to find them more easily.

Feel free to share your Addons in our [discord server](https://discord.gg/4pYjW9btNc) so we can see your creations!

# Help
If you are having problems making your own Addon, reach out to us in our [discord server](https://discord.gg/4pYjW9btNc)!