```
commands:
    restrictedcreative:
        permission: restrictedcreative.commands.main

permissions:
    restrictedcreative.*:
        description: Allows everything.
        default: false
        children:
            restrictedcreative.commands.*: true
            restrictedcreative.bypass.*: true
            
    restrictedcreative.commands.*:
        description: Allows every command.
        default: OP
        children:
            restrictedcreative.commands.main: true
            restrictedcreative.commands.reload: true
            restrictedcreative.commands.delete: true
    restrictedcreative.bypass.*:
        description: Allows to bypass everything.
        default: false
        children:
            restrictedcreative.bypass.separate-invs: true
            restrictedcreative.bypass.force-armor: true
            restrictedcreative.bypass.track.save-blocks: true
            restrictedcreative.bypass.track.remove-drops: true
            restrictedcreative.bypass.disable.interact.inventories: true
            restrictedcreative.bypass.disable.interact.signs: true
            restrictedcreative.bypass.disable.interact.entities: true
            restrictedcreative.bypass.disable.item.drop: true
            restrictedcreative.bypass.disable.item.pickup: true
            restrictedcreative.bypass.disable.commands: true
            restrictedcreative.bypass.disable.middle-click: true
            restrictedcreative.bypass.combat.pvp: true
            restrictedcreative.bypass.combat.pve: true
            restrictedcreative.bypass.blacklist: true

    restrictedcreative.commands.main:
        description: Allows to use the main command.
        default: OP
    restrictedcreative.commands.reload:
        description: Allows to use the reload command.
        default: OP
    restrictedcreative.commands.delete:
        description: Allows to use the delete command.
        default: OP
        
    restrictedcreative.bypass.disabled-worlds:
        description: Allows to go into disabled worlds in creative mode.
        default: false
    restrictedcreative.bypass.separate-invs:
        description: Allows to have same inventory for both creative and survival/adventure.
        default: false
    restrictedcreative.bypass.force-armor:
        description: Allows to bypass armor forcing in creative mode.
        default: false
    restrictedcreative.bypass.track.save-blocks:
        description: Allows to place blocks in creative mode that will not be saved.
        default: false
    restrictedcreative.bypass.track.remove-drops:
        description: Allows to get drops from blocks placed in creative mode.
        default: false
    restrictedcreative.bypass.disable.interact.inventories:
        description: Allows to interact with inventories in creative mode.
        default: false
    restrictedcreative.bypass.disable.interact.signs:
        description: Allows to interact with signs in creative mode.
        default: false
    restrictedcreative.bypass.disable.interact.entities:
        description: Allows to interact with entities in creative mode.
        default: false
    restrictedcreative.bypass.disable.item.drop:
        description: Allows to drop items in creative mode.
        default: false
    restrictedcreative.bypass.disable.item.pickup:
        description: Allows to pick items up in creative mode.
        default: false
    restrictedcreative.bypass.disable.item.throw:
        description: Allows to throw and shoot items in creative mode.
        default: false
    restrictedcreative.bypass.disable.commands:
        description: Allows to use disabled commands in creative mode.
        default: false
    restrictedcreative.bypass.disable.middle-click:
        description: Allows to copy inventory contents with middle-click in creative mode.
        default: false
    restrictedcreative.bypass.combat.pvp:
        description: Allows to hit other players while in creative mode.
        default: false
    restrictedcreative.bypass.combat.pve:
        description: Allows to hit other entities while in creative mode.
        default: false
    restrictedcreative.bypass.blacklist:
        description: Allows to use items/blocks listed in blacklist while in creative mode.
        default: false
```