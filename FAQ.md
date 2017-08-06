# 常见问题
# Frequently Asked Questions
这些是我经常被问到的问题，我很高兴你在直接问我之前看了这些问题。
These are some of the questions I get asked quite frequently. I'd appreciate it if you check to see if your question has already been answered here before asking me directly. 

### 我在用 EssentialsChat 然后它不工作了
### I'm using EssentialsChat and it's not working
请确保你在使用最新版的 [EssentialsX](https://ci.drtshock.net/job/essentialsx/) 并且你安装了 [Vault](https://dev.bukkit.org/bukkit-plugins/vault/)。EssentialsX 的 X 是很重要的，老的版本不会工作。
Please make sure you are using the latest version of [EssentialsX](https://ci.drtshock.net/job/essentialsx/) and you have [Vault](https://dev.bukkit.org/bukkit-plugins/vault/) installed on your server. The "**X**" part of Essentials**X** is important - the older versions of Essentials do not work.

### 我在哪里安装 LuckPerms 呢？
### Where do I install LuckPerms?
如果你在运行很多的服务器，你应该将 LuckPerms 放入每个服务器的 plugins 文件夹。
If you run a network of servers, you should install LuckPerms into the plugin folder of every server you want to use LuckPerms on.
如果你想使用 BungeeCord 来应用权限，你需要将 LuckPermsBungee.jar 放入 BungeeCord 插件文件夹。
If you also want to use LuckPerms to apply permissions on your BungeeCord proxy, you should place LuckPermsBungee.jar into your BungeeCord plugins folder.
如果你选择只在 BungeeCord 安装 LuckPerms，他将不会影响任何 Spigot/Sponge 服务器的权限检查，如果你想要使用 LuckPerms，你必须将 LuckPerms 安装在这些服务器。
If you choose to only install LuckPerms on your BungeeCord proxy, it will have no impact on any permission checks performed by plugins on any backend Spigot/Sponge servers. If you want that functionality, you need to install LuckPerms on those servers too.

### 我可以只在 BungeeCord 安装 LuckPerms 吗？
### Can I just install LuckPerms on BungeeCord?
在 BungeeCord 上的权限系统是完全独立于 Spigot/Sponge 服务器的。
The permissions system used on BungeeCord is completely separate from the systems used on the backend Spigot/Sponge server.
如果你想让 Spigot/Sponge 的权限检查被 LuckPerms 处理的话，在每个 Spigot/Sponge 服务器都安装 LuckPerms。
If you want the permission checks performed by Spigot/Sponge plugins to be handled by LuckPerms, install LuckPerms on your Spigot/Sponge server.
如果你想让 BungeeCord 服务器的权限检查被 LuckPerms 处理，在 BungeeCord 服务器安装 LuckPerms。
If you want the permission checks performed by BungeeCord plugins to be handled by LuckPerms, install LuckPerms on your proxy.
你可以只在 BungeeCord 安装 LuckPerms，但是 Spigot/Sponge 服务器的权限检查将不会被 LuckPerms 处理。
You **can** just install it on the proxy, but any checks which are performed by Spigot/Sponge plugins will not be handled by LuckPerms.

### 我应该怎样在多个服务器中同步权限呢？
### How do I get permissions to sync across multiple servers
将每个 LuckPerms 连接到同一个 MySQL/MongoDB 服务器，你可以使用 /luckperms sync 来从数据库获得最后的权限更新。你也可以 [建立一个通讯服务](https://github.com/lucko/LuckPerms/wiki/Instant-Update-Propagation#messaging-services) 来立刻在你的服务器之间同步更改。
Connect each LuckPerms installation to the same MySQL/MongoDB server. You can use `/luckperms sync` to pull the latest changes from the database. You can also [setup a Messaging Service](https://github.com/lucko/LuckPerms/wiki/Instant-Update-Propagation#messaging-services) to have your changes sync instantly between servers.

### LuckPerms 不能连接到我的 Redis 服务器
### LuckPerms cannot connect to my Redis server
检查以下是否正常：
Check that the following is correct:

* 你正阿紫使用正确的地址和端口
* You are using the correct address and port
* 你的密码是正确的
* Your password is correct
* 没有防火墙规则阻拦了连接
* There are no firewall rules blocking the connection
* Redis 服务器正在运行
* The Redis server is actually running

### LuckPerms 不能连接到我的 MySQL 服务器
### LuckPerms cannot connect to my MySQL server
检查以下是否正常：
Check that the following is correct:

* 你正在使用正确的地址和端口
* You are using the correct address and port
* 你使用了正确的用户名 / 密码
* You are using the correct username / password
* 数据库存在并且用户可以访问
* That the database exists and is accessible by the user
* 该服务器在线并且接受连接
* That the server is online & accepting connections
* 没有防火墙规则阻拦了连接
* There are no firewall rules blocking the connection
* MySQL 正确绑定了端口，并且安装 LuckPerms 的服务器可以访问
* MySQL is bound to the correct port, and is accessible from the server where LuckPerms is installed
* 检查 MySQL 的连接限制没有超过，默认 LuckPerms 会使用 10 个连接，如果你有过多的插件连接了同一个服务器，你需要增加这个限制。
* Check that your MySQL max connections limit is not being exceeded. By default, LuckPerms will use 10 connections per server. If you have lots of plugins connecting to the same server, you will need to increase this limit.

如果你得到了 `Communications link failure` 的错误，或者由于超时导致的错误，那么上面的有一条是不正常的。
If you are getting `Communications link failure` errors, or errors relating to a timeout, then something from the list above is incorrect.

给玩家 LuckPerms 表的权限，使用
To give the user access to the LuckPerms tables, execute:
```sql
GRANT ALL PRIVILEGES ON [databasename].* TO '[username]'@'[ipaddress]';
```
记得替换 [ ] 里的东西。

比如：
```sql
GRANT ALL PRIVILEGES ON luckperms.* TO 'luck'@'%';
```

接着当你完成这个更改后，使用
```sql
FLUSH PRIVILEGES;
```
