To uninstall the datapack run `/function humvil:cmd/uninstall/main` before removing it from the datapacks/mods folder, that will remove all scoreboards and more stuff that the datapack uses.

> [!NOTE]  
> Villagers that are humanized that are very far away may not be affected by this changes, so you can run the following commands manually if that happens:

```mcfunction
/execute as @e[tag=humvil.human] run kill @s
/execute as @e[tag=humvil.human.transformed] run data remove entity @s CustomName
/effect clear @e[tag=humvil.human.transformed] minecraft:invisibility
/execute as @e[tag=humvil.human.transformed] run attribute @s minecraft:scale modifier remove humvil:cover_human_hitbox
/execute as @e[tag=humvil.human.transformed] run attribute @s minecraft:scale modifier remove humvil:cover_human_hitbox_baby
/tag @e[tag=humvil.human.transformed] add humvil.uninstall.not_this
/tag @e remove humvil.human.transformed
```

If you are still having problems with the datapack you can ask for help in our [discord server](https://discord.gg/4pYjW9btNc).