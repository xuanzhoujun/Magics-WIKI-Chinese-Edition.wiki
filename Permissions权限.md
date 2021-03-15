# Permissions 欺压百姓

大多数Magic的权限都可以用于命令的使用，除少数只应该给管理员使用


## 快速入门

通常情况下，管理员最好拥有以下权限以使用Magic所有的命令和物品:

```
Magic.commands.*
Magic.create.*
```

Magic.*  _绝不是_ 一个合适的权限, 有许多权限需要适用于跳过检测或其他的功能，当然了我们不一定一直都要使用这些功能。如果你要跳过一些技能检测的话，给自己OP未尝不是一个更好的选择

玩家不必要有什么特殊的权限，见下文详解。

## Player Permissions 玩家权限

**默认地，所有玩家都有权使用法杖和所有法术**. 
很容易，你可以通过给玩家负权限以限制:

* -Magic.wand.use : 玩家不能使用法杖
* -Magic.use.\<wandname\> : 玩家不能使用指定的法杖或魔法物品
* -Magic.wand.craft : 玩家不能合成法杖
* -Magic.cast.* : 玩家不能释放任何一个法术
* Magic.cast.\<spellname\> : 玩家可以释放某一法术

**默认地,玩家是不能使用任何命令的(只能通过法杖一类释放了)**. 
Magic的权限遵从格式： "Magic.commands.\<命令\>.\<子命令\>". 例如:

* Magic.commands.mskills : 玩家可以使用/mskills 技能选择器
* Magic.commands.spells : 玩家可以使用/spells 命令

## Mod and Admin Permissions 管理员的权限

可能也需要限制一些物品或法杖不让管理员使用，默认情况下他们的确可以通过命令生成任何物品

* Magic.commands.mgive : 可以生成物品或法杖
* Magic.commands.wand :  只可以生成法杖
* -Magic.create.* :  不可以生成物品或法杖
* Magic.create.wand : 可以生成法杖名"wand"
* Magic.create.battle : 可以生成法杖名"battle"
* Magic.create.stone : 可以生成石头
* Magic.create.hylian_shield : 可以生成 hylian_shield（海拉尔之盾，不知道是玩塞尔达的梗还是Mod物品名） 物品

## Bypass Permissions 跳过权限

下面的权限默认OP有，可以跳过许多种检测:

* Magic.bypass : 跳过大部分的限制检测
* Magic.bypass_build : The player may cast spells that are otherwise build-restricted
* Magic.bypass_break : The player may cast spells that are otherwise break-restricted
* Magic.bypass_pvp : The player may cast spells that are otherwise PVP-restricted
* Magic.bypass_restricted : The player may build with restricted materials
* Magic.bypass_hidden : The player may see hidden spells in lists and tab-completion
* Magic.override_bind: : The player may use wands bound to other players
* Magic.bypass : The player may bypass other permission checks
* Magic.wand.override_drop : The player may drop undroppable wands and put them in chests
* Magic.wand.override_locked : The player may reconfigured locked wands
* Magic.wand.override_stash : The player may place a bound wand into a chest
* Magic.wand.use.protected : Player can use a wand with the "protected" flag set, meaning they are invincible
* Magic.wand.use.powered : Player can use a wand with the "powered" flag set, meaning they bypass certain restrictions

## Item Spawning Permissions

* Magic.commands.mgive : Player can use /mgive to spawn any item
* Magic.commands.wand : Player can use /wand to spawn wands
* Magic.create.<name> : Player can use /wand or /mgive to get a specific wand. All wands are available by default.
* -Magic.create.* : Negate this permission to use per-item/wand permissions for /wand and /mgive

## Wand Modification Permissions

These commands can be used to modify wand items

* Magic.commands.wand.describe : Player can use /wand describe to list information about a wand
* Magic.commands.wand.add : Player can use /wand add to add spells and brushes to wands
* Magic.commands.wand.add.spell.<spellname> : Player may add a specific spell to a wand. All spells are allowed by default.
* Magic.commands.wand.add.material : Player may add a material to a wand. True by default.
* Magic.commands.wand.bind : Player can bind a wand to themselves
* Magic.commands.wand.unbind : Player can unbind a wand
* Magic.commands.wand.remove : Player can use /wand remove to remove spells and brushes from a wand
* Magic.commands.wand.create : Player can use /wand create to change an item into an empty wand
* Magic.commands.wand.destroy : Player can use /wand destroy to turn a wand into a normal item
* Magic.commands.wand.delete : Player can use /wand delete to delete a saved wand template
* Magic.commands.wand.enchant : Player can use /wand enchant to upgrade a wand randomly
* Magic.commands.wand.name : Player can use /wand name to rename a wand
* Magic.commands.wand.list : Player can use /wand list to see all wands
* Magic.commands.wand.save : Player can use /wand save to save a wand item to a new config template
* Magic.commands.wand.fill : Player can use /wand fill to add all available spells to a wand
* Magic.commands.wand.configure : Player can use /wand configure to change wand properties
* Magic.commands.wand.upgrade : Player can use /wand upgrade to upgrade wand properties
* Magic.commands.wand.duplicate : Player can use /wand duplicate to create a copy of a wand
* Magic.commands.wand.organize : Player can use /wand organize to reorganize their spell inventory
* Magic.commands.wand.restore : Player can use /wand restore to retrieve missing bound wands
* Magic.commands.wand.unlock : Player can use /wand unlock to unlock a locked wand and modify it
* Magic.commands.wand.override : Player can use /wand override to change cast overrides on a wand

## Remote Wand Modification

The /wandp command permissions follow the same format as the /wand command. 
/wandp <player> <subcommand> Works just like /wand <subcommand> but acting as another player. This can be used to make changes to a wand that another player is holding.

* Magic.commands.wandp.* : Player can use /wandp commands on behalf of another player.

## Mage Configuration

* Magic.commands.mage.debug : Player can turn on debug information for themselves or another player
* Magic.commands.mage.check : Player can check permissions for spell casting, breaking, building, etc
* Magic.commands.mage.getdata : Player can check mage data or spell casts
* Magic.commands.mage.setdata : Player can modify mage data or spell casts
* Magic.commands.mage.reset : Player can completely reset a mage's data

## Item Manipulation

The /mitem command can be used in-game to modify non-wand items

* Magic.commands.mitem.add :        Add enchantments, attributes or lore
* Magic.commands.mitem.remove :     Remove enchantments, attributes or lore
* Magic.commands.mitem.describe :   Show information about an item
* Magic.commands.mitem.duplicate :  Create a copy of an item
* Magic.commands.mitem.destroy :    Destroy an item
* Magic.commands.mitem.skull :      Create a custom skull based on data in a book
* Magic.commands.mitem.save :       Save an item as a new template
* Magic.commands.mitem.delete :     Delete a saved item
* Magic.commands.mitem.worth :      Show the value of an item
* Magic.commands.mitem.type :       Change the type of an item
* Magic.commands.mitem.export :    Export all items, names and worth a CSV file

## Magic Mobs

Magic mob spawning and management commands:

* Magic.commands.mmob spawn : Spawn a custom Magic mob
* Magic.commands.mmob list :  List custom mob types
* Magic.commands.clear                       Clear custom mobs from all loaded worlds

## Image Maps

There are specific permissions for the /mmap command

* Magic.commands.mmap load :      Load a new image map
* Magic.commands.mmap list :      List all loaded image maps
* Magic.commands.mmap give :      Give a player an image map
* Magic.commands.mmap import :      Import image maps from Pixelator

## Command-Line Casting

The /cast command can be used in-game to cast spells. 

* Magic.commands.cast : Player can use /cast
* Magic.commands.cast.parameters : Player can use parameters with /cast

Casting with parameters can be **very dangerous**, this should really only be given to server owners or highly trusted admins. For example, "/cast fire" is fine, but you probably don't want "/cast fire radius 1000".

## Miscellaneous Admin Commands

* Magic.commands.magic.load : Reload spells.yml, wands.yml, config.yml and messages.yml. (And the defaults)
* Magic.commands.magic.[save|clean|search|list| .. etc] : All commands follow the same pnode format.

This list may not be complete, check [plugin.yml](https://github.com/elBukkit/MagicPlugin/blob/master/Magic/src/main/resources/plugin.yml) for a full list of permissions