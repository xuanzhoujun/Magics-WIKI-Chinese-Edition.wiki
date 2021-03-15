### Commands 命令

默认地，有几项命令的权限已经给予OP。试试看用TAB补全一下指令吧！(e.g. /mgive TAB) 查看游戏内的帮助

请点开 [The page on permissions](https://github.com/elBukkit/MagicPlugin/wiki/Permissions)(Permissions权限) 以查看更多权限相关的细节

#### Wand Commands 法杖命令

-   **/wand** : 创建一个新的、空的法杖.
-   **/wand \<名字\>** : 创建一个法杖，但是基于wands.yml中已经预设的法杖
-   **/wand list** : 列出wands.yml中可用的法杖列表模版
-   **/wand enchant \[#等级\]** : 随机添加技能和配置到法杖
-   **/wand add \技能名\>** : 在手持的法杖上面添加一个技能
-   **/wand restore** : 恢复玩家丢失的法杖
-   **/wand organize** : 重构法杖上的技能
-   **/wand fill** : 把所有已知的（而且有权限的）技能绑定到法杖上面
-   **/wand remove \<技能名\>** : 清除当前手持法杖上全部技能
-   **/wand configure \<属性\> \<数值\>** : 编辑法杖的可配置项(详见下文)
-   **/wand upgrade \<属性\> \<数值\>** : 编辑法杖的可配置项，但是不会降低任何数值（见下文）
-   **/wand override \<参数\> \<数值\>** : 修改法杖释放技能的方式
-   **/wand bind** : 绑定法杖，这样就只有你自己才能用了
-   **/wand unbind** : 取消绑定, 包括已经保存的备份
-   **/wand save \<名字\>** : 储存法杖并添加到新配置模板
-   **/wand delete \<id\>** : 删除一个法杖模版
-   **/wand combine \<法杖\>** : 向现有的模版套入新的法杖(更新覆盖)
-   **/wand add brush \<材质\>** : 添加当前手持法杖的新材质
-   **/wand remove brush \<材质\>** : 移除当前手持法杖的一个材质
-   **/wand name \<名字\>** : 命名法杖(你也可以通过铁砧改名)
-   **/wand describe** : 列出法杖的所有配置项，与 "configure"一同使用
-   **/wand unlock** : 解锁一个锁定的法杖，以便于编辑 ("/wand configure locked "可以锁定)
-   **/wand create** : 基于你手持的物品创建一个新法杖
-   **/wand destroy** : 取消手持法杖的附带效果 (**相当于摧毁**) 
-   **/wand duplicate** : 创建一个你手上法杖的副本
-   **/wand enchant xp : 提升你所有的XP等级(消耗XP)到法杖。可通过命令方块制作一个升级系统**
-   **/wandp \<玩家\> \<...\>** : 这样就可以使用/wand 系命令来指定玩家使用/wand命令了

用于配置和升级的法杖可用的参数Wand configuration parameters for "configure" and "upgrade":

[法杖参数](https://github.com/elBukkit/MagicPlugin/wiki/WandParameters)

#### The mgive Command Mgive命令

/mgive 命令运作时类似于原版或Ess的/give命令。可以通过这一命令给予玩家任何物品，包括魔法物品如法杖、技能或升级。同样地，可以给予玩家XP, 同时这个命令或许还可以解决/xp命令的无效故障

-   **/mgive [玩家] \<物品\> [数量]** : 最基本的命令格式。只有物品是必填项
-   **/mgive [玩家]** elder : 给予[玩家] 一个“Elder”法杖
-   **/mgive [玩家]** sp 100 : 给予[玩家] 100 技能点
-   **/mgive [玩家]** sp:100 : 给予[玩家] 一个价值100技能点的物品
-   **/mgive fling 32** : 给你自己 32次 "fling" 技能的使用权。这个使用权可以堆叠，也可以放到箱子里面或者丢给其他玩家
-   **/mgive [玩家] xp 200** : 给予 [玩家] 200 XP, 即便他手持着法杖也有效
-   **/mgive [玩家] gold\_nugget 32** : 给予 [玩家] 32 金粒。物品格式必须遵从Bukkit's材质
-   **/mgive spell:wolf** :给你自己"wolf" 法术。“spell:”、“wand:”、“upgrade:”这类前缀可用来区分同名项
-   **/mgive book:engineering** : "book:\<类别\>" 的物品将会创建一本技能书，所有属于这一类别的技能都会被囊括在内，同时标明Lore和消耗
-   **/mgive book:all** : 创建一本无所不能的技能书，按技能排列、囊括全部的技能

#### The /mmob command

Please see the section on [Magic Mobs](MagicMobs) for mmob command reference!

#### The /mitem command

Please see the section on [Custom Items](CustomItems) for mitem command reference!

#### Utility Commands

-   **/magic load** : Reload config files, update spell configurations.
-   **/magic save** : Force saving of player data. Also saves other
    data, like lost wands and image maps.
-   **/magic commit** : Commit all changes (like casting "Commit" on all
    players)
-   **/magic cancel** : Cancel all in-progress construction batches.
-   **/magic list [wands | automata | maps | tasks] \<玩家\>** : List
    all lost wands, maps or automata. The "tasks" parameter can be used
    to check for runaway tasks in any plugin.
-   **/magic clean \<玩家\>** : Clear unowned lost wands, or a
    specific player's lost wands.
-   **/magic clean ALL** : Clear all wands from all worlds.
-   **/spells** : Lists all spells that a player knows about. A player
    may view detailed information about any spells they have permission
    to cast. This command is safe to give to players, though it removes
    some of the *mystery*. Players can see the same information in-game
    about spells they have on their wands (via the lore tooltips).

#### The Mage Command

The mage command can be used to check or modify specific player informatino.

-  **/mage check \<玩家\>** : Check permissions for a player given their location and active spell
-  **/mage debug \<玩家\>** : Toggle debug output for a specific player
-  **/mage describe \<玩家\> [spell/data]** : Dump information about a player- spell casts, stored data, etc.
-  **/mage configure \<玩家\> \<spell/data\> \<数值\>** : Set player information, change spell casts, etc
-  **/mage reset \<玩家\>** : Completely reset all stored data for a player

#### The Cast Command

The **/cast** in-game command is very powerful. It lets you cast any
spell directly, but (more importantly) it lets you use "command line
parameters" to play around with the configurable spell system. Many
spells in Magic are based on the same "building block" spell, using
parameters. By tweaking those parameters yourself, you can create
some interesting and powerful spells. A server admin can then make them
"official" spells by adding them to spells.yml, so players can use the
new spell on their wands.

As an example, the "boom", "kamikazee", "kaboom" and "nuke" spells are
all variants of "BoomSpell", tweaking the "size" parameter (mainly). A
"nuke" for instance is "size 20" - want to see what a 10x nuke would
look like? Try **/cast boom size 200** ... but be forewarned, it's not
pretty!

Parameters to the cast command follow the same name and format as in
spells.yml, and are passed in pairs - e.g. `/cast <spell> <param>
<value> <param> <value>`. Browsing through the default spells.yml
is the best way to get a feel for what your options are.

[Detailed spell parameter documentation](https://github.com/elBukkit/MagicPlugin/wiki/SpellParameters)

### Debugging Utilities

While working on new spells, you may find a few useful utilities:

#### **/cast**

The cast command can be used to quickly try out different parameters for spells. See above.

#### **/wand override**

The /wand override command can be used to modify the way a specific wand casts a spell. Examples:
```
# Make all spells cast by this wand permanent (dangerous!)
/wand override bypass_undo true
# Decrease the cooldown on only the blink spell
/wand override blink.cooldown 0
# Slow down Magic Missile
/wand override missile.velocity 5
```

#### **/mage debug**

This will enable debug output for spells cast by the specified player. A number can be provided to increase level of detail of output.
```
# Toggle debug on/off. 
/mage debug [玩家]
# Show a ton of information, may flood your chat
/mage debug [玩家] 20
```

#### **/mage check**

Useful for debugging issues with permissions. If a spell seems randomly uncastable by a player, use this command on them while they are holding a wand with that spell active.

#### **/wand save**

If you have created or modified a wand in-game, you can save it to a configuration file. For instance "/wand save awesome" will save the wand in your hand to a new config file in "plugins/Magic/wands/awesome.yml". The wand will be available to spawn as normal using /wand or /mgive.