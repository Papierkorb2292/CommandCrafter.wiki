The following features are accessible directly within the game:

- Auto-completion for NBT in the chat and in the command block UI (This is toggleable with the `add-ingame-suggestions` config)
- Copying item data using `F3+I` (Vanilla only copies block or entity). If you press `F3+I` whilst holding an item in your hand and not looking at a block/entity, or whilst hovering over an item in your inventory, a `/give` command for that item with its components will be put in your clipboard. Additionally, if you press shift, the `/give` command will be generated with the default components that the item type has.
- Auto-completion for character names in `\N{...}` in SNBT strings
- The `command_crafter:shorten_nbt` gamerule. Setting this gamerule to `false` allows you to disable the ellipsis that vanilla Minecraft usually adds to long SNBT. Defaults to `true`