这教程包括如何使用LuckPerms插件设置和管理玩家的前缀，后缀以及元数据。

如果你已经对这些概念很熟悉了，或是只想查看本插件如何实现更改，你应该阅读[命令使用](https://github.com/lucko/LuckPerms/wiki/Command-Usage#meta---lp-user-user-meta---lp-group-group-meta-) 页面的 “section” 小节。

# 关键术语
### 前缀/后缀
Minecraft服务器上的前缀和后缀代指你聊天用户名前后的文本。

举个例子，在下列的聊天中：
```
[Admin] Luck the great: Hello!
```
玩家的前缀是`"[Admin] "`部分，玩家的后缀是`" the great"`部分。

### 元数据
有时元数据指“选项”或“变量”，元数据是跟权限组有关的额外数据部分。与权限不同的是，元数据分成两部分，一部分是“关键字”，另一部分是“值”。

关键字就是元数据的名字，值就是关键字所代表的数据。

举个例子，我的用户有下列的元数据，这元数据代表我最多能设置5个家，然后我的用户名应该是蓝色的。
```
max-homes = 5
username-color: blue
```

## 是谁提供了对这些的支持？
一般来说，提供服务器管理权限的插件就有能够让你设置，管理和储存玩家的前缀，后缀和元数据的功能，这对于LuckPerms插件来说也一样。、

有时，提供这些设置的权限插件也能够直接在游戏中应用这些值。但是这对于LuckPerms来说不是它能做到的任务，你需要安装另一款额外的插件来在游戏聊天中应用，关于这点我们稍后详述。

## How do prefixes/suffixes/meta get stored
Prefixes and suffixes in LuckPerms are converted and stored as permission nodes. You'll notice that when you add a prefix or suffix to a user/group, that a new entry will appear in their permissions data which relates to the value you set. Why do it this way? Well, it makes things much easier from a programming point of view to have everything stored in the same place, and in similar formats. It also means you can easily manipulate prefix and suffix data in the same way you do for permissions.

Prefixes and suffixes are split up into two parts
* **Weight** - this is just a number which determines the priority of the prefix/suffix. A higher number = a higher weight and a higher priority. 
* **Value** - what the actual value of the prefix is.

A prefix of "[Admin] ", set with a weight of 100 translates into the permission: `"prefix.100.[Admin] "`.

A similar system is used for meta. A meta pair, `favourite-color = red` would translate into the permission: `"meta.favourite-color.red"`.

## How does prefix/suffix weight work
Prefixes and suffixes can be inherited in the same way as permissions. This means that LuckPerms needs to determine which prefix/suffix to actually use for a player, when it gets requested.

When another plugin asks for a Users prefix/suffix, LuckPerms will:
* Collect all of the prefixes/suffixes the user has and inherits together
* Sorts them according to their weight, where a higher weight number = a higher priority
* Then selects the prefix/suffix with the highest weight to go on to represent the player.

If two entries with the same weight are found, the one closest to the user is used first. Closest meaning the one that was discovered first by the plugin when searching the inheritance tree for data.

## How do I actually set prefixes and suffixes for a user
For example, if I want people in the admin group to have the "&c[Admin] " prefix, and people in the mod group to have the "&d[Mod] " prefix, I would run:

* /lp creategroup admin
* /lp creategroup mod
* /lp group admin parent add mod
* /lp group admin meta addprefix 100 "&c[Admin] "
* /lp group mod meta addprefix 90 "&d[Mod] "

If I then decided I wanted to change admins prefix to use the "&4" color, to remove the previously set value, I'd run:
* /lp group admin meta removeprefix 100

This would remove all prefixes set to admin with a weight of 100. I could then re-set the new prefix value.

The command usage for setting prefixes/suffixes temporarily follows the same format as the commands for adding temporary permissions, or parent groups.

The full command usages can be found [**here**](https://github.com/lucko/LuckPerms/wiki/Command-Usage#meta---lp-user-user-meta---lp-group-group-meta-). The commands for adding and removing meta are also documented there.

## How do I see the prefixes/suffixes a user or group has
The easiest way to debug issues with prefixes/suffixes is to use the info command.

For example: `/lp user Luck meta info`. This will list all of the prefixes, suffixes and meta a user has and inherits, and will order the entries by weight, so you can easily see which values are being applied.

Another useful command is the general user info command: `/lp user Luck info`. If the player is online on the server, this will show you which of their prefixes is currently being provided to plugins looking to read data from LuckPerms.

## Displaying prefixes and suffixes
As mentioned earlier, LuckPerms does not handle any of the chat formatting for you. You will need to install an external plugin to do it for you.

Some recommendations are listed below.

### Bukkit/Spigot
LuckPerms has support for **any** chat formatting plugin which can read data from [Vault](https://dev.bukkit.org/projects/vault). You need to have Vault installed on your server for this to work.

If you're having issues with a plugin not picking up data correctly, please make sure the output of `/vault-info` shows that data is being read from LuckPerms.

Some popular chat formatting plugins which work with Vault include:
* [EssentialsXChat](https://ci.drtshock.net/job/EssentialsX/) - an updated fork of the original Essentials plugin. (the 'X' is important!)
* [ChatEx](https://dev.bukkit.org/projects/chatex)
* [DeluxeChat](https://www.spigotmc.org/resources/deluxechat.1277/) - you can use either the Vault or LuckPerms placeholders.
* [ChatControl](https://www.spigotmc.org/resources/10258/) - also supports a bunch of other stuff to help manage the chat.

This is by no means a definitive list. Anything that supports Vault also supports LuckPerms!


### BungeeCord
* [gChat](https://github.com/lucko/gChat) (written by me :wink:)
* [MultiChat](https://www.spigotmc.org/resources/multichat.26204/)
* [BungeeChat](https://www.spigotmc.org/resources/bungee-chat.12592/)

### Sponge
* [Nucleus](http://nucleuspowered.org/) - an "essentials" like plugin, which also includes a [module for chat formatting](http://nucleuspowered.org/docs/modules/chat.html).