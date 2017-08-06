LuckPerms 有内置的支持其他的权限插件轻松迁移到 LuckPerms 的功能。
LuckPerms has built in support to allow easy migration of permissions data from existing permissions plugins to LuckPerms.

## 开始之前
## Before we get started
需要注意的是这个系统还不是那么的完美，在绝大多数情况下，它在转变数据时相当不错，但是不是所有的数据都是相同的，并且有时我可能没有考虑这么多。
It should be noted that this system is not perfect. It will do a pretty decent job at converting all of your existing data, and works perfectly in *most cases*. However, not all data is the same, and there are sometimes things I haven't accounted for.

LuckPerms 有和其他权限插件相同的地方，但是有些部分从根本上不同，有些迁移运用了一些技巧。
LuckPerms has some similarities with other permission plugins, however, some parts are fundamentally different, and therefore sometimes automatic migration is tricky.

另外，让插件迁移你的所有的数据意味着你没有机会学习任何一个 LuckPerms 命令，这可能会是一个麻烦的地方，如果你是从 PermissionsEx 或者 GroupManager 迁移来的数据，你应该看看 [GM PEX 的等同命令](https://github.com/lucko/LuckPerms/wiki/GM-&-PEX-Command-Equivalents)
Additionally, letting the plugin migrate all of your data for you means you will not have a chance to learn any of the LuckPerms commands. This may become an issue later on. If you're migrating from PermissionsEx or GroupManager, you might [find this page useful](https://github.com/lucko/LuckPerms/wiki/GM-&-PEX-Command-Equivalents).

如果你使用了老版本的权限插件，或者你根本不喜欢的，现在可能是一个机会来重新构建清理，顺便学习 LuckPerms 的命令！
If you have an old permissions setup, or a setup you're not completely happy with, now might be a great time to have a restructure and cleanup, and a chance to learn LuckPerms commands in the process!

不？！就喜欢你现在的权限插件？让我们来迁移。
Nope?! Happy with what you have? Let's migrate.  
   
   
## 目前支持的插件
## Currently supported plugins
| Bukkit / Spigot       | BungeeCord            | Sponge                |
|-----------------------|-----------------------|-----------------------|
| GroupManager          | BungeePerms           | PermissionsEx         |
| PermissionsEx         |                       | PermissionManager     |
| zPermissions          |                       |                       |
| PowerfulPerms         |                       |                       |
| bPermissions          |                       |                       |


# 如何
# How to
迁移的处理很简单，但是每个平台可能有不同。
The migration process is fairly simple, however it varies slightly for each platform.

1. 将 LuckPerms jar 文件放入你的服务器文件夹。
1. Place the LuckPerms jar file in your servers plugin folder. ([How to?](https://github.com/lucko/LuckPerms/wiki/Setup))
2. 保证两个权限插件的文件夹在同一个文件夹里（现在还不要卸载）
2. Ensure that the jar of the plugin you are migrating from is **also** in the plugins folder. (don't uninstall it just yet!)
3. 开启服务器，你可以在活跃的服务器来进行这个操作，但是我建议在没有人的服务器上进行。
3. Start your server up. You can technically carry out the process on a live production server, however I advise that if possible, you do it on a server with no players.

**运行一下命令: `lp migration <插件名>`**
**Run the following command: `/lp migration <plugin name>`**   

有些插件需要你填写额外的选项/标签，如果需要，你会在迁移之前被通知。
Some plugins also require you to specify extra options/flags. If any are needed, you will be notified in chat before the migration begins.

接着只需要让 LuckPerms 处理剩下的事了！你将会被提示迁移进度，完成时也会被提示。
Then, just let LuckPerms handle the rest! You will be notified of the migration progress, and then notified again once it has finished.

当处理完成，停止服务器，移除其他权限插件的 jar，再次开启你的服务器。
When the process has finished, stop the server, remove the other jar file, and start your server again.

控制台的输出一定是冗长繁杂的，以 "(LP) LOG" 开头的命令都可以忽略，但是栈堆信息不应该忽略（一般表示出现了什么问题）。如果你的迁移输出含有栈堆信息，请反馈给我，更多的信息在这一个页面的底部。
The console output during the migration process is purposely verbose and spammy. Messages starting with "(LP) LOG" can be ignored, however stack traces shouldn't be (they usually mention some sort of exception). If your migration output contains stack traces, please report them to me. More info at the bottom of this page. 

## PowerfulPerms
处理 PowerfulPerms 的过程更加复杂。
The process for PowerfulPerms is more complicated.

玩家的信息只有在加入服务器时才被加载，插件 API 没有方法一次性获得所有的玩家的数据。
Users are only loaded into the plugin when they join the server, and the plugins API does not expose a way to get all players from its backend.

这意味着我们在导入数据时，我们必须得查询 PowerfulPerms MySQL 表来获得所有玩家的信息。
This means that during the import process, we have to query the PowerfulPerms MySQL tables to get a list of all users.

命令使用将会不同。
The command usage is therefore different.

`/luckperms migration powerfulperms [address] [database] [username] [password] [db table]`

解释：
Where:
* address = MySQL 服务器的 IP 地址，比如 127.0.0.1:3306
* address = the address and port of your MySQL server e.g. 127.0.0.1:3306
* database = PowerfulPerms 插件使用的数据库的名称
* database = the name of the database where your PowerfulPerms data is stored
* username = SQL 服务器登入需要的用户名
* username = the username to login to the SQL server
* password = SQL 服务器登入需要的密码
* password = the password to login to the SQL server
* db table = 存储玩家数据的表名（尽管我们只关注 UUID 列表）
* db table = the name of the table where player data is stored (although we're only concerned about a list of uuids).

默认的表名，据我所知，是 "players"，但是如果你添加了表名的前缀，你需要添加他们。
The default db table, as far as I know, is "players", however if you have an added table prefix, you will need to include that too.

比如如果我的表的前缀是 "pp_"，那么 db table = "pp_players"（不需要引号）
e.g. if my table prefix is "pp_", the db table should = "pp_players". (without the quotes)

比如: `/luckperms migration powerfulperms 127.0.0.1:3306 minecraft root passw0rd players`
For example: `/luckperms migration powerfulperms 127.0.0.1:3306 minecraft root passw0rd players`

# 错误
# Errors
如果这个命令不存在，请检查这个插件是否正确加载。
If it seems that the command does not exist, check your server's startup log to check if the plugin you are importing from loaded correctly.

如果处理没有完成，并且打印了错误消息，请在 GitHub 提交 issue 或者 [在这里联系我](https://github.com/lucko/LuckPerms/wiki#cant-find-something)，我将尽力尽可能快的回复你。
If the process doesn't complete and prints an error message, please submit an Issue on GitHub or [contact me here](https://github.com/lucko/LuckPerms/wiki#cant-find-something). I'll try to reply to you ASAP.