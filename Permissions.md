_From plugin.yml:_
```
permissions:
    rc.*:
        description: Allows everything.
        default: false
        children:
            rc.commands.*: true
            rc.bypass.*: true
            rc.convert.*: true
            
    rc.commands.*:
        description: Allows every command.
        default: OP
        children:
            rc.commands.main: true
            rc.commands.reload: true
            rc.commands.delete: true
            rc.commands.convert: true
    rc.bypass.*:
        description: Allows to bypass everything.
        default: false
        children:
            rc.bypass.disabled-worlds: true
            rc.bypass.disabled-regions: true
            rc.bypass.separate-invs: true
            rc.bypass.separate-effects: true
            rc.bypass.remove-invalid-items: true
            rc.bypass.armor: true
            rc.bypass.track.save-blocks: true
            rc.bypass.track.remove-drops: true
            rc.bypass.disable.interact.inventories: true
            rc.bypass.disable.interact.signs: true
            rc.bypass.disable.interact.entities: true
            rc.bypass.disable.interact.breeding: true
            rc.bypass.disable.item.drop: true
            rc.bypass.disable.item.pickup: true
            rc.bypass.disable.commands: true
            rc.bypass.disable.move: true
            rc.bypass.disable.middle-click: true
            rc.bypass.combat.pvp: true
            rc.bypass.combat.pve: true
            rc.bypass.blacklist.items.name: true
            rc.bypass.blacklist.items.lore: true
            rc.bypass.blacklist.place: true
            rc.bypass.blacklist.interact: true
            rc.bypass.blacklist.break: true

    rc.commands.main:
        description: Allows to use the main command.
        default: OP
    rc.commands.reload:
        description: Allows to use the reload command.
        default: OP
    rc.commands.delete:
        description: Allows to use the delete command.
        default: OP
    rc.commands.convert:
        description: Allows to use the conversion command.
        default: OP
        
    rc.bypass.disabled-worlds:
        description: Allows to go into disabled worlds in creative mode.
        default: false
    rc.bypass.disabled-regions:
        description: Allows to enter creative mode and place blocks/items in disabled regions in creative mode.
        default: false
    rc.bypass.separate-invs:
        description: Allows to have same inventory for both creative and survival/adventure.
        default: false
    rc.bypass.separate-effects:
        description: Allows to have same potion effects for both creative and survival/adventure.
        default: false
    rc.bypass.remove-invalid-items:
        description: Allows to use invalid items (also items with custom NBT).
        default: false
    rc.bypass.armor:
        description: Allows to bypass armor forcing in creative mode.
        default: false
    rc.bypass.track.save-blocks:
        description: Allows to place blocks in creative mode (and/or using WorldEdit) that will not be saved.
        default: false
    rc.bypass.track.remove-drops:
        description: Allows to get drops from blocks placed in creative mode.
        default: false
    rc.bypass.disable.interact.inventories:
        description: Allows to interact with inventories in creative mode.
        default: false
    rc.bypass.disable.interact.signs:
        description: Allows to interact with signs in creative mode.
        default: false
    rc.bypass.disable.interact.entities:
        description: Allows to interact with entities in creative mode.
        default: false
    rc.bypass.disable.interact.breeding:
        description: Allows to breed animals in creative mode.
        default: false
    rc.bypass.disable.item.drop:
        description: Allows to drop items in creative mode.
        default: false
    rc.bypass.disable.item.pickup:
        description: Allows to pick items up in creative mode.
        default: false
    rc.bypass.disable.item.throw:
        description: Allows to throw and shoot items in creative mode.
        default: false
    rc.bypass.disable.commands:
        description: Allows to use disabled commands in creative mode.
        default: false
    rc.bypass.disable.move:
        description: Allows to move below and above disabled Y levels in creative mode.
        default: false
    rc.bypass.disable.middle-click:
        description: Allows to copy inventory contents with middle-click in creative mode.
        default: false
    rc.bypass.combat.pvp:
        description: Allows to hit other players while in creative mode.
        default: false
    rc.bypass.combat.pve:
        description: Allows to hit other entities while in creative mode.
        default: false
    rc.bypass.blacklist.items.name:
        description: Allows to have items with blacklisted names in their inventory while in creative mode.
        default: false
    rc.bypass.blacklist.items.lore:
        description: Allows to have items with blacklisted lores in their inventory while in creative mode.
        default: false
    rc.bypass.blacklist.place:
        description: Allows to place items/blocks listed in blacklist while in creative mode.
        default: false
    rc.bypass.blacklist.interact:
        description: Allows to use/interact with items/blocks listed in blacklist while in creative mode.
        default: false
    rc.bypass.blacklist.break:
        description: Allows to break items/blocks listed in blacklist while in creative mode.
        default: false
```

In addition to above list:
```
    rc.bypass.blacklist.place.<Material enum>:
        description: Allows to place specific item/block listed in blacklist while in creative mode.
        default: OP
    rc.bypass.blacklist.interact.<Material enum>:
        description: Allows to use/interact with specific item/block listed in blacklist while in creative mode.
        default: OP
    rc.bypass.blacklist.break.<Material enum>:
        description: Allows to break specific item/block listed in blacklist while in creative mode.
        default: OP
    rc.bypass.disable.interact.inventories.<InventoryType enum>:
        description: Allows to interact with specific inventory types in creative mode.
        default: false
```
Available values are listed here (for the latest Spigot version):
* Material enums - https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
* InventoryType enums - https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.html