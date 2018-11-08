**Current default config file:** https://github.com/Prunt/RestrictedCreative/blob/master/config.yml

## Database
* **type**: _mysql_ or _sqlite_
* **username**: name of the mysql database user
* **password**: mysql user's password
* **host**: mysql host name or ip (without the port)
* **port**: mysql port, default is 3306
* **database**: name of the database used
* **table**: name of the table used

***

## Converter
EXPERIMENTAL - be sure to make a backup first!  
REMEMBER: converter only works for MySQL databases, so be sure to use MySQL for both previous plugin and this plugin as well before converting
* **cc**: find _db-prefix_ setting from your old Creative Control config and copy the value here
* **sc**: find _MySQL.TableName_ setting from your old ShareControl config and copy the value here

***

# General
* **save-interval**: time in ticks (20 ticks = 1 second) between each sync to database (recommended: 1200 - 36000)
* **track**: whether to save blocks/items placed in creative mode and remove their drops
* **worldedit**: REQUIRES WORLDEDIT
  * **enabled**: whether to save blocks/items placed with WorldEdit in creative mode and remove their drops
  * **extended**: whether to save blocks/items placed with WorldEdit in any gamemode and remove their drops (above must be true)
* **separate-invs**: whether creative and survival/adventure inventories should be separate
* **remove-invalid-items**: REQUIRES PROTOCOLLIB  
Whether to remove invalid items (with custom NBT, too long names, too big enchantment levels etc) from creative players' inventories.  
Invalid items include _BARRIER, COMMAND, COMMAND_CHAIN, COMMAND_REPEATING, COMMAND_MINECART, HUGE_MUSHROOM_1, HUGE_MUSHROOM_2, MOB_SPAWNER, GRASS_PATH, STRUCTURE_BLOCK, STRUCTURE_VOID, DRAGON_EGG_
* **disabled-worlds**: list of worlds this plugin is disabled in; by default, creative players can't travel to worlds listed here; if you want to allow every world, delete the list and put _[]_ after _disabled-worlds:_
* **command**:
  * **description**: the main command description
  * **aliases**: other forms of the main command
* **regions**: if both modules are enabled, it will allow players to use creative mode in both their owned regions and whitelisted ones
  * **owner-based**: REQUIRES WORLDGUARD OR GRIEFPREVENTION
    * **enabled**: whether using creative should be limited to region(s) owned by the player
    * **allow-members**: whether using creative should be also allowed in region(s) the player is a member in (above must be true) REQUIRES WORLDGUARD
  * **whitelist**: REQUIRES WORLDGUARD
    * **enabled**: whether using creative should be limited to listed region(s)
    * **list**: list of WorldGuard region names (CaSe SeNsItIvE) where entering creative mode (via the main command) and placing blocks/items in creative mode is allowed
* **armor**:
  * **enabled**: whether to automatically put non-removable colored armor on creative players
  * **color**: leather armor "Minecraft color value" (from this site, for example: https://minecraftcommand.science/armor-color)
* **permissions**:
  * **enabled**: whether or not to give special permissions to players in creative mode
  * **vault**: whether or not to use Vault to handle permissions - REQUIRES VAULT
  * **list**: list of permissions that are added, when player is put into creative mode, and removed, when their creative mode is removed; to remove a permission instead of adding, just add "-" in front of it
* **disable**:
  * **move**:
    * **below-y**: if a creative player goes below specified Y level (height), their creative mode will be removed (set to -1 to disable)
    * **above-y**: if a creative player goes above specified Y level (height), their creative mode will be removed (set to -1 to disable)
  * **interact**:
    * **inventories**: whether to disable interaction with inventories (chests, hoppers, villagers etc)
    * **entities**: whether to disable interaction (right-clicking) with entities (breeding, armor stands, touch holograms etc, excluding item frames)
    * **breeding**: whether to disable animal breeding (this setting won't affect anything if above "entities:" is set to "true"); 1.10+ ONLY
  * **item**:
    * **drop**: whether to disable dropping items in creative mode 
    * **pickup**: whether to disable item pickup in creative mode
    * **throw**: whether to disable throwing/shooting items (splash potions, eggs, arrows etc)
  * **commands**: list of (lowercase) commands which are disabled for creative players; uses powerful RegEx - http://regexr.com/ (listed command must be matched 100% in order for it to be blocked, that's why `(.*)` are used); if you want to allow every command, delete the list and put _[]_ after _commands:_
  * **combat**:
    * **pvp**: whether to disable player vs player combat
    * **pve**: whether to disable player vs entity combat
  * **creation**:
    * **wither**: whether to disable creating Wither from creative blocks
    * **snow-golem**: whether to disable creating Snow Golem from creative blocks
    * **iron-golem**: whether to disable creating Iron Golem from creative blocks

***

## Messages
If you wish to disable a message, replace it with _''_. Text formatting is supported - http://minecraft.gamepedia.com/Formatting_codes.  
* _%mills%_ is replaced with time taken by the task (only on _db-done_)
* _%blocks%_ is replaced with number of blocks processed by the task (only on _db-added_, _db-removed_, _db-loaded_)
* _%material%_ is replaced with material name of the block (only on _block-added_, _block-removed_, _block-info-true_, _block-info-false_)
* _%total%_ is replaced with total blocks and entities count (only on _block-stats_)

***

## Blacklists
Available values are listed here (for the latest Spigot version): https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html.  
If you want to allow everything, delete the list and put _[]_ after _use:_, _interact:_, _break:_, _name:_ and/or _lore:_
* **items**:
  * **name**: list of names (or parts of them) of items that will be confiscated from creative players
  * **lore**: list of lores (or parts of them) of items that will be confiscated from creative players
* **place**: list of items that creative players cannot place
* **interact**:
  * **in-hand**: list of items that, while holding in hand, creative players cannot use/interact with anything.  
Also blocks items from being placed, but for that use "blacklists.place".  
_INK_SACK_ is blacklisted, because bone meal is also an Ink Sac and it can be used to grow trees too quickly.  
_EYE_OF_ENDER_s, for example, are blacklisted because they drop or become a part of the End portal when shot, which is interfering with survival experience.  
If you use a version below 1.10 and want to disable animal breeding (but not interacting with entities), this is a good place to list items used in breeding.  
If you use 1.8.x, comment out (add _#_ in front) or delete _SPLASH_POTION_ and _LINGERING_POTION_, because they will throw errors, and add _POTION_.
  * **on-ground**: list of items that, while placed in the world, creative players cannot use/interact with.  
_SIGN_s are blacklisted, because some shop plugins allow selling items by clicking on a sign.  
_JUKEBOX_es and _FLOWER_POT_s are blacklisted, because they could be used to smuggle stuff into survival mode.
* **break**: list of items that creative players cannot break
## Whitelist
Available values are listed here (for the latest Spigot version): https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html.  
If you want to exclude a block/item from being tracked, add it into the list (see blacklist for example format).  
If you want to track everything, leave it as default: _[]_ after _whitelist:_.