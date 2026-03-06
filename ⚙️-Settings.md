You can check the **default** configuration by:
- Pressing in-game "Esc" -> "Data Packs..." -> "Humanoid Villagers" -> "Config..."

or...

- Running `/trigger humvil.open_dialog` -> "Config..."

<hr/>

Here are all the settings the datapack currently has:

### "Human skins will be selected from"
- Default: `Players that have joined this world and random ones`
- About: Specifies which skins can be used when generating new villagers.
- Options: `Players that have joined this world and random ones`, `Only players that have joined this world` and `Only random ones`.

### "The main hand for the humans will be"
- Default: `Random (90% for right-handed and 10% for left-handed)`
- About: Specifies which hand will be the main hand for the villager.
- Options: `Random (90% for right-handed and 10% for left-handed)`, `Always right-handed` and `Always left-handed`.
- Other: If `Random` is selected, by default chances are 90% for right-handed and 10% for left-handed, but they can be changed using the slider below the setting. If `40` is specified in the slider, it means that there will be a '40%` chance for it to be right-handed and the rest (in this case `60%`) for it to be left-handed.

### "Specify which entities can be humanized"
- Default: `All villagers`
- About: Specifies which villagers will be humanized.
- Options: `Only naturally spawning villagers & zombified villagers, once they have been cured, from structures (villages, igloo...)`, `All villagers` and `Only transform the specified entities (via manual tags and functions)`.

### "Humans inherit equipment from its original entity"
- Default: `True`
- About: Whether the humanized entity will preserve its equipment it had (example: if a zombie villager that had an iron helmet is cured then it will still have its iron helmet).

### "Hide the "NPC" tag below the mannequin's name"
- Default: `True`
- About: Whether the `NPC` tag of Mannequins is hidden or not.

### "Override the "NPC" tag below the mannequin's name"
- Default: `False`
- About: Whether to override the `NPC` tag of Mannequins.
- Other: If `True`, you can use the text below to override it.

### "Allow for animations in humans (such as double crouching when near a player or make them swim when in water...)"
- Default: `True`
- About: Whether to have Humans play certain animations or not (such as double crouching when looking at an entity).


### "Allow for conversations between Humans and Players"
- Default: `True`
- About: Whether to have Humans and Players conversate with each other.
- Other: If `True`, you can use the slider below to customize the chance per tick for a conversation to happen (defaults to `1` or 0.01%) and the one below the other to customize the cooldown between conversations an entity can participate in (defaults to `30s`).

### "Hide..."
- Default: `False` (all)
- About: Whether to hide or not a specific part of the skin of Humans.
- Options: You can customize independently: `cape`, `jacket`, `left sleeve`, `right sleeve`, `left leg pants`, `right leg pants` and the `hat`.