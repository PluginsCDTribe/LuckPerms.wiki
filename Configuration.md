不同平台的 LuckPerms 的配置文件可以在这里找到。
The main configuration file for LuckPerms can be found at these locations.

| 平台          | 位置                                                                                                                      |
|---------------|-------------------------------------------------------------------------------------------------------------------------------|
| Bukkit/Spigot | [`/plugins/LuckPerms/config.yml`](https://github.com/lucko/LuckPerms/blob/master/bukkit/src/main/resources/config.yml)        |
| BungeeCord    | [`/plugins/LuckPerms/config.yml`](https://github.com/lucko/LuckPerms/blob/master/bungee/src/main/resources/config.yml)        |
| Sponge        | [`/config/luckperms/luckperms.conf`](https://github.com/lucko/LuckPerms/blob/master/sponge/src/main/resources/luckperms.conf) |

请注意配置文件不能在有新配置的时候自动添加，如果文件中没有找到任何东西，我们将使用默认选项。
Links to the default file for each platform are above. Please note that the configuration does not automatically update when new options are added. The default options are used if nothing is found in the file.

## 索引
### 基础
* [`server`](#server)
* [`include-global`](#include-global)
* [`include-global-world`](#include-global-world)
* [`apply-global-groups`](#apply-global-groups)
* [`apply-global-world-groups`](#apply-global-world-groups)
* [`use-server-uuids`](#use-server-uuids)
* [`log-notify`](#log-notify)
* [`world-rewrite`](#world-rewrite)
* [`group-name-rewrite`](#group-name-rewrite)
* [`temporary-add-behaviour`](#temporary-add-behaviour)
* [`primary-group-calculation`](#primary-group-calculation)
### 权限计算
* [`apply-wildcards`](#apply-wildcards)
* [`apply-regex`](#apply-regex)
* [`apply-shorthand`](#apply-shorthand)
##### Bukkit
* [`apply-bukkit-child-permissions`](#apply-bukkit-child-permissions)
* [`apply-bukkit-default-permissions`](#apply-bukkit-default-permissions)
* [`apply-bukkit-attachment-permissions`](#apply-bukkit-attachment-permissions)
##### Bungee
* [`apply-bungee-config-permissions`](#apply-bungee-config-permissions)
##### Sponge
* [`apply-sponge-implicit-wildcards`](#apply-sponge-implicit-wildcards)
* [`apply-sponge-default-subjects`](#apply-sponge-default-subjects)
### 服务器管理员 / Vault (仅 Bukkit 版本)
* [`enable-ops`](#enable-ops)
* [`auto-op`](#auto-op)
* [`commands-allow-op`](#commands-allow-op)
* [`use-vault-server`](#use-vault-server)
* [`vault-server`](#vault-server)
* [`vault-include-global`](#vault-include-global)
* [`vault-ignore-world`](#vault-ignore-world)
* [`vault-debug`](#vault-debug)
### 存储
* [`storage-method`](#storage-method)
* [`watch-files`](#watch-files)
* [`split-storage`](#split-storage)
* [`data`](#data)
* [`pool-size`](#pool-size)
* [`table-prefix`](#table-prefix)
* [`sync-minutes`](#sync-minutes)
* [`messaging-service`](#messaging-service)
* [`auto-push-updates`](#auto-push-updates)
* [`redis`](#redis)


## 基础
___
### `server`
服务器的名称，用于制定服务器的权限。
The name of the server, used for server specific permissions.   
如果设置为 "global" 这个设置将会被忽略，更多关于服务器指定的权限可以在[这里](https://github.com/lucko/LuckPerms/wiki/Advanced-Setup)找到。
If set to "global" this setting is ignored. More details about how server specific permissions are groups work can be found [here](https://github.com/lucko/LuckPerms/wiki/Advanced-Setup).

##### 示例
```yaml
server: global
```

___
### `include-global`
这个服务器的玩家是否应该应用他们的全局权限。（没有指定服务器的权限）
If players on this server should have their global permissions applied. (permissions that were not set with a specific server).
如果这个选项被设置为 false，只有指定在此服务器的权限才会被应用。如果上方的 "server" 选项设置为 global，请不要将其设置为 false。更多的有关服务器指定的权限可以在[这里](https://github.com/lucko/LuckPerms/wiki/Advanced-Setup)找到。
If this option is set to false, only permissions that were specifically set to apply on this server will apply. Do not set to false if the "server" option above is set to global. More details about how server specific permissions are groups work can be found [here](https://github.com/lucko/LuckPerms/wiki/Advanced-Setup).

##### 示例
```yaml
include-global: true
```

___
### `include-global-world`
与上方的选项相似，只是这个选项用于世界的设定。如果设置为 false，只有指定了世界的权限才会被应用至玩家。任何没有指定世界的权限都不会被应用。
Similar to the option above, except this works with worlds. If set to false, only permissions that are set in specific worlds will be given to users. Any permissions set without a specific world context will not be applied.

##### 示例
```yaml
include-global-world: true
```

___
### `apply-global-groups`
这个选项与 "include-global" 选项类似，但是此选项更改了组的继承设定。
This option operates in the same manner as "include-global", except changes the setting for group inheritance.
当计算玩家的权限时，插件将会给继承树设定范围，递归解析组成员关系。如果这个设置设置为 false，如果一个组没有被应用，那么它的父组都不会被计算，继承查询将会在此终止。
When calculating a players permissions, the plugin will scale the inheritance tree, resolving group memberships recursively. If this setting is set to false, and as a result, a group is not "applied", then none of that groups parents will be considered, and the inheritance lookup will stop at that point.
这意味着就算一个玩家没有在一个特定服务器直接继承一个组，如果这个组通过了一个没有指定服务器的组继承，这个组将不会被应用。
This means that even if a player indirectly inherits a group on a specific server, the group will not be applied if it is inherited through a non-server specific group.

举个例子，当设置为 false，使用以下设置：
For example, with this setting false, and the following setup:

```
User "Luck" inherits from group "admin" globally, and admin inherits from "default" on a specific server.
```

尽管 Luck 在指定服务器上继承了默认组，它将不会被应用，因为继承查询在 admin 停止。admin 的父组将不被考虑。
Even though Luck inherits default on the specific server, it will not be applied, because the inheritance lookup stops at admin. The parent groups of admin are therefore never even considered.

##### 示例
```yaml
apply-global-groups: true
```

___
### `apply-global-world-groups`
与上面的选项相似，但是这个选项用于世界的设定。如果设置为 false，只有指定了世界的组才会被分配，给用户解析。任何没有指定世界的组都不会被应用。
Similar to the option above, except this works with worlds. If set to false, only groups that are set in specific worlds will be assigned and resolved for users. Any groups set without a specific world context will not be applied.

##### 示例
```yaml
apply-global-world-groups: true
```

___
### `use-server-uuids`
如果使用服务器的UUID，或者根据之前的连接的用户名来查询，那么这个设定应该使用 true，除非你很确定你在做什么。
If UUIDs should be pulled from the server, or looked up by username based upon previous connections. This setting should be kept set to true, unless you're sure you know what you're doing.
一般的，当这个选项设置为 true 时，当玩家登入时，LuckPerms 将会使用服务器提供的用户名/UUID来标识玩家。这个在大多数的服务器都是适用的。
Normally, when this is set to true: when a player logs in, LuckPerms will use the username / uuid provided by the server to identify the player. This is fine for the majority of servers.
当设置为 false，LuckPerms 将会检查玩家是否曾经在服务器登录过，如果找到了一个玩家，那么之前映射的UUID将会被使用，否则将会回到默认的使用服务器的UUID的方法。
When set to false, LuckPerms will first check to see if someone has joined previously with the same username. If a player is found, then the previous UUID mapped to that username will be used. Otherwise, it will fallback to the standard method of retrieving uuids from the server.
在离线模式（破解版）的服务器，玩家的UUID基于他们的用户名创建。
On offline mode (cracked) servers, a players UUID is generated based upon their username.
**重要**
**Important:**
如果你在运行一个 BungeeCord 服务器，你必须开启 IP forward 设置，这将让服务器使用正确的UUID。
If you are running a BungeeCord proxy, you *must* have IP forwarding setup, in order for the backend server to use the correct uuid for players.
[Spigot](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/) [Sponge](https://docs.spongepowered.org/stable/en/server/getting-started/bungeecord.html). SpongeForge 推荐使用 [HexaCord](https://github.com/HexagonMC/BungeeCord), 这是一个 BungeeCord 分支，支持 Forge 的 IP forwarding。
Guides for this can be found [here for Spigot](https://www.spigotmc.org/wiki/bungeecord-ip-forwarding/), and [here for Sponge](https://docs.spongepowered.org/stable/en/server/getting-started/bungeecord.html). SpongeForge users are advised to use [HexaCord](https://github.com/HexagonMC/BungeeCord), a BungeeCord fork, which supports IP forwaring for Forge.
如果你的 BungeeCord 代理运行于离线模式并且你使用了 Spigot，你也应该像下方一样开启 IP forwarding，但是推荐你安装 [Paper](https://ci.destroystokyo.com/job/PaperSpigot/) 并设置 paper.yml 中的 `bungee-online-mode: false`。
If your BungeeCord proxy is running in offline mode & you are running Spigot, you should still be setting up ip forwarding as described above. However, it is reccomended that you install [Paper](https://ci.destroystokyo.com/job/PaperSpigot/) and set `bungee-online-mode: false` in paper.yml.
如果还有什么原因导致了你无法设置 Ip forwarding，你可能需要将其设置为 false，请确保这样做之前你知道这样做的后果。
If for whatever reason you are unable to setup IP forwarding, you may need to set this option to false. Make sure you are aware of the consequences before you do this.

##### 示例
```yaml
use-server-uuids: true
```

___
### `log-notify`
当任何权限被修改后是否向玩家发送长的提醒。提醒将只发送给拥有正确权限的用户。
If the plugin should send log notifications to users whenever permissions are modified. Notifications are only sent to those with the appropriate permission to recieve the notification. 
提醒可以在游戏中使用 `/lp log notify off` 临时关闭。
Notifications can also be disabled temporarily in-game using `/lp log notify off`

##### 示例
```yaml
log-notify: true
```

___
### `world-rewrite`
允许你给发送的世界设置别名，别名附加于真正的世界名，递归应用。
Allows you to set "aliases" for the worlds sent forward for context calculation. These aliases are provided in addittion to the real world name. Applied recursively.

##### 示例
```yaml
world-rewrite:
  world_nether: world
  world_the_end: world
```

___
### `group-name-rewrite`
允许你设置组名的别名。它们是纯粹的显示名称，实际上的名称不会改变，只有命令/信息的输出会改变。
Allows you to set "aliases" for group names. These are purely display names, the actual underlying name of the group does not change. Only the output in commands/messages are affected.

##### 示例
```yaml
group-name-rewrite:
  default: Member
```

___
### `temporary-add-behaviour`
控制临时的权限/父类/元数据，默认是 `deny`
Controls how temporary permissions/parents/meta should be accumulated. The default behaviour is `deny`.
* accumulate - 任何添加的节点将被添加
* **`accumulate`** - the duration of any existing nodes will just be added to the new duration
* replace - 临时的节点持续的最长的时间，其他的节点将被忽略
* **`replace`** - the longest duration will be kept, any others nodes will be forgotten
* deny - 如果你试图添加一个重复的临时节点命令将被拒绝
* **`deny`** - the command will just fail if you try to add a duplicate temporary node

##### 示例
```yaml
temporary-add-behaviour: deny
```

___
### `primary-group-calculation`
LuckPerms 如何决定用户的主组，Bukkit/Bungee 默认的是 `stored`，Sponge 默认的是 `parents-by-weight`。
How should LuckPerms determine a users "primary" group. The default behaviour for Bukkit/Bungee is `stored`, and the default for Sponge is `parents-by-weight`.
* stored - 使用存储的记录在文件/数据库的数据
* **`stored`** - use the value stored against the users record in the file/database
* parents-by-weight - 使用用户权重最高的父组
* **`parents-by-weight`** - use the users most highly weighted parent
* all-parents-by-weight - 像上面的一样，但是计算所有的继承，包括直接继承和间接继承
* **`all-parents-by-weight`** - same as above, but calculates based upon all parents inherited from both directly and indirectly

##### 示例
```yaml
primary-group-calculation: stored
```

___


## Permission Calculation
___
### `apply-wildcards`
插件是否应用带有通配符的权限。
If the plugin should apply wildcard permissions.
如果插件的作者没有提供他们自己的通配符权限，那么开启这个选项将会让 LuckPerms 转换它们。Bukkit 尤其不认同这种做法，但是它们在管理员中间适用的相当普遍。在 Sponge，这个选项控制 "node.part.*" 类型的通配符是否生效。
If plugin authors do not provide their own wildcard permissions, then enabling this option will allow LuckPerms to parse them instead. Bukkit especially did not endorse this practice, however it has become common among server administrators. On Sponge, this setting control whether "node.part.*" style wildcards will function.

##### 示例
```yaml
apply-wildcards: true
```

___
### `apply-regex`
插件是否转换正则表达式权限。
If the plugin should parse regex permissions.
如果设置为 true，LuckPerms 将会检测任何正则表达式权限，正则表达式权限节点以 "r=" 开头，返回所有匹配这个节点的请求。如果你没有任何正则表达式权限的设置，开启这个将没有任何性能的影响。这个特点的更多信息可以在[这里](https://github.com/lucko/LuckPerms/wiki/Advanced-Setup#regex)找到。
If set to true, LuckPerms will detect any regex permissions, marked with "r=" at the start of the node, and return all requests matching the node. If you do not have any regex permissions setup, enabling this option will have no impact on performance. More info on this feature can be found [here](https://github.com/lucko/LuckPerms/wiki/Advanced-Setup#regex).

##### 示例
```yaml
apply-regex: true
```

___
### `apply-shorthand`
是否允许GLOB风格的速记权限。
If the plugin should resolve and apply any shorthand (GLOB style) permissions.
更多这个特性的信息可以在[这里](https://github.com/lucko/LuckPerms/wiki/Advanced-Setup#shorthand-permissions)找到。
More info on this feature can be found [here](https://github.com/lucko/LuckPerms/wiki/Advanced-Setup#shorthand-permissions).

##### 示例
```yaml
apply-shorthand: true
```

___
### `apply-bukkit-child-permissions`
插件是否应用Bukkit子权限。
If the plugin should apply Bukkit child permissions.
插件的作者可以给他们的插件定义自定义权限结构，如果设置为 true，LuckPerms 将会使用他们。
Plugin authors can define custom permissions structures for their plugin, which will be resolved and used by LuckPerms if this setting is enabled.
这个选项是默认启用的，因为这是一个基础的Bukkit特性，大多数的服务器管理员都需要，但是如果你不希望使用这个系统，它将可以被安全关闭。
This is enabled by default, as it is a standard Bukkit feature, which most server admins expect to work. However, if you'd prefer not to use this system, it can be safely disabled.

##### 示例
```yaml
apply-bukkit-child-permissions: true
```

___
### `apply-bukkit-default-permissions`
插件是否应该应用Bukkit的默认权限。
If the plugin should apply Bukkit default permissions.
插件作者可以给所有的用户默认权限，或者设置应该/不应该给OP玩家。如果这个设置为 false，LuckPerms将会忽略这些默认权限。
Plugin authors can define permissions which should be given to all users by default, or setup permissions which should/shouldn't be given to opped players. If this option is set to false, LuckPerms will ignore these defaults.
这个选项是默认启用的，因为这是一个基础的Bukkit特性，大多数的服务器管理员都需要，但是如果你不希望使用这个系统，它将可以被安全关闭。
This is enabled by default, as it is a standard Bukkit feature, which most server admins expect to work. However, if you'd prefer not to use this system, it can be safely disabled.

##### 示例
```yaml
apply-bukkit-default-permissions: true
```

___
### `apply-bukkit-attachment-permissions`
插件是否应该应用Bukkit的附加权限。
If the plugin should apply Bukkit attachment permissions.
服务器的其他插件可以添加它们自身的"权限附加"到玩家，这允许大量的玩家附加权限持续到回话结束，或者被移除。如果这个设置被设置为 false，LuckPerms 在考虑玩家是否有某一特定的权限时，将不会包括这些附加的权限。
Other plugins on the server are able to add their own "permission attachments" to players. This allows them to grant players additional permissions which last until the end of the session, or until they're removed. If this option is set to false, LuckPerms will not include these attachment permissions when considering if a player should have access to a certain permission.
你在开启这个选项后可能会见到一个小的性能提升，关闭 OP 系统后，这个系统可以非常有效的阻止恶意插件给玩家任意权限的尝试。
You may also see a slight performance improvement by enabling this feature. Combined with disabling the OP system, this system can be quite effective at disabling malicious attempts by plugins to grant arbitrary permissions to players.
这个选项是默认启用的，因为这是一个基础的Bukkit特性，大多数的服务器管理员都需要，但是如果你不希望使用这个系统，它将可以被安全关闭。
This is enabled by default, as it is a standard Bukkit feature, which most server admins expect to work. However, if you'd prefer not to use this system, it can be safely disabled.

##### 示例
```yaml
apply-bukkit-attachment-permissions: true
```

___
### `apply-bungee-config-permissions`
插件是否应用 BungeeCord config.yml 里设置的权限和组。
If the plugin should apply the permissions & groups defined in the BungeeCord config.yml
如果设置为 false，LuckPerms 将会忽略这些值。
If set to false, LuckPerms will ignore these values.
这个是默认关闭的，因为所有的权限都应该通过 LuckPerms 来设置，这样他们可以在游戏中查看和编辑。
This is disabled by default, as permissions should really be defined within LuckPerms, so they can be viewed and edited in-game alongside everything else.

##### 示例
```yaml
apply-bungee-config-permissions: false
```

___
### `apply-sponge-implicit-wildcards`
插件是否解析并应用Sponge的通配符集成系统的权限。
If the plugin should resolve and apply permissions according to Sponge's implicit wildcard inheritance system.
如果一个玩家获得了 `example`，那么他将自动获得 `example.function` 权限，`example.another`，`example.deeper.nesting` 等。
That being: If a user has been granted `example`, then the player should have also be automatically granted `example.function`, `example.another`, `example.deeper.nesting`, and so on.
如果这个选项被设置为 false，系统将不会被应用。
If this option is set to false, this system will not be applied.
这个选项是默认启用的，因为这是一个基础的Sponge特性，大多数的服务器管理员都需要，但是如果你不希望使用这个系统，它将可以被安全关闭。
This is enabled by default, as it is a standard Sponge feature, which most server admins / plugin authors expect to work. However, if you'd prefer not to use this system, it can be disabled.

##### 示例
```hocon
apply-sponge-implicit-wildcards=true
```

___
### `apply-sponge-default-subjects`
插件是否应用Sponge的默认权限。
If the plugin should apply Sponge default subject permissions.
插件将会授予玩家一组默认权限，如果设置为 false，那么插件将在考虑玩家是否拥有某权限时忽略这一组权限。
Plugins can manipulate a set of default permissions granted to all users. If this option is set to false, the plugin will ignore this data when considering if a player has a permission.
这个选项是默认启用的，因为这是一个基础的Sponge特性，大多数的服务器管理员都需要，但是如果你不希望使用这个系统，它将可以被安全关闭。
This is enabled by default, as it is a standard Sponge feature, which most server admins / plugin authors expect to work. However, if you'd prefer not to use this system, it can be disabled.

##### 示例
```hocon
apply-sponge-default-subjects=true
```


## Server Operator / Vault (Bukkit version only)
___
### `enable-ops`
是否使用原版的OP系统。
If the vanilla OP system should be used.
如果设置为 false，所有玩家都不是 op，op/deop 命令将被禁止。
If set to false, all users will be de-opped, and the op/deop commands will be disabled.

##### 示例
```yaml
enable-ops: true
```

___
### `auto-op`
如果设置为 true，任何拥有 "luckperms.autoop" 权限的玩家将会自动设置为服务器OP。
If set to true, any user with the permission "luckperms.autoop" will automatically be granted server operator status.
这个权限可以被继承，或者设置在特定的服务器/世界，临时的等等。另外，设置此选项为 true 将会强制上方的选项 "enable-ops" 为 false。所有的用户都将被 deop 直到他们有了这个权限节点，并且 op/deop 命令将被禁止。
This permission can be inherited, or set on specific servers/worlds, temporarily, etc. Additionally, setting this to true will force the "enable-ops" option above to false. All users will be de-opped unless they have the permission node, and the op/deop commands will be disabled.
有一点需要注意的是，自动OP检测只有在玩家进入服务器和切换世界时生效，这意味着，简单的移除他们的权限并不会自动去除玩家的OP，玩家必须重新登陆才能使其生效。
It is important to note that this setting is only checked when a player first joins the server, and when they switch worlds. Therefore, simply removing this permission from a user will not automatically de-op them. A player may need to relog to have the change take effect.
推荐使用这个选项而不是简单的分配一个 "*" 权限。
It is recommended that you use this option instead of assigning a single '*' permission.

##### 示例
```yaml
auto-op: false
```

___
### `commands-allow-op`
OP玩家是否有权限使用 LuckPerms 指令。
If opped players should be allowed to use LuckPerms commands.
设置为 false 将只允许有命令指定的权限的玩家使用。
Set to false to only allow users who have the permissions access to the commands

##### 示例
```yaml
commands-allow-op: true
```

___
### `use-vault-server`
下方的 `vault-server` 选项是否应该使用。
If the `vault-server` option below should be used.
当这个选项设置为 false 时，"server" 值用于 Vault 操作。
When this option is set to false, the server value defined above under "server" is used for Vault operations.

##### 示例
```yaml
use-vault-server: false
```

___
### `vault-server`
Vault 操作中使用的服务器名称。
The name of the server used within Vault operations.
如果你不想让 Vault 操作为特定服务器，将其设置为 "global"。
If you don't want Vault operations to be server specific, set this to "global".
只有当 `use-vault-server` 设置为 true 时生效。
Will only take effect if `use-vault-server` is set to true above.

##### 示例
```yaml
vault-server: global
```

___
### `vault-include-global`
玩家组接受元数据时是否考虑全局权限。
If global permissions should be considered when retrieving meta or player groups.

##### 示例
```yaml
vault-include-global: true
```

___
### `vault-ignore-world`
Vault 操作是否应该忽略提供的世界参数。
If Vault operations should ignore any world arguments if supplied.
默认情况下，如果没有提供世界参数，权限将会设置在玩家当前的世界。（Vault 的设计给满分）。设置为 true 来更改这项操作的结果。
By default, if a world argument is not supplied, permissions will be set on the players current world. (Vault design is just 10/10). Set this to true to change this behaviour.

##### 示例
```yaml
vault-ignore-world: false
```

___
### `vault-debug`
LuckPerms 是否应当在一个插件使用了 Vault 的功能后打印 debug 信息。
If LuckPerms should print debugging info to console when a plugin uses a Vault function

##### 示例
```yaml
vault-debug: false
```


## Storage
___
### `storage-method`
插件应该使用哪个存储方法。
Which storage method the plugin should use.
查看[这里](https://github.com/lucko/LuckPerms/wiki/Choosing-a-Storage-type)查看支持的所有类型。
See [here](https://github.com/lucko/LuckPerms/wiki/Choosing-a-Storage-type) for a full list of supported types.
接受： `mysql`, `mariadb`, `postgresql`, `sqlite`, `h2`, `json`, `yaml`, `mongodb`
**Accepts:** `mysql`, `mariadb`, `postgresql`, `sqlite`, `h2`, `json`, `yaml`, `mongodb`
如果你的 MySQL 支持，那么 `mariadb` 选项比 `mysql` 更好，`h2` 当然也比 `sqlite` 更好。
If your MySQL server supports it, the `mariadb` option is preferred over `mysql`. `h2` is also generally preferred over `sqlite`.

##### 示例
```yaml
storage-method: h2
```

___
### `watch-files`
当使用基于文件的存储系统，LuckPerms将会监视数据文件的变化，并在文件变化被检测到的时候自动规划更新数据、
When using a file-based storage type, LuckPerms will monitor the data files for changes, and then schedule automatic updates when changes are detected.
如果不想让这个发生，那么将此选项设置为 false。
If you don't want this to happen, set this option to false.

##### 示例
```yaml
watch-files: true
```

___
### `split-storage`
分离存储允许你为不用的数据类型使用不同的存储选项。
The split storage section allows you to use multiple storage options for different types of data.
不同类型的数据有：
**The different types of data are:**
* user - 关于用户的数据，包含权限、父组和元数据
* **`user`** - data about users, including their permissions, parents and meta
* group - 关于组的数据，包括了组权限、继承组和元数据
* **`group`** - data about groups, including their permissions, parents and meta
* track - 关于轨道的数据（或者说是梯子）
* **`track`** - data about tracks (or so called "ladders")
* uuid - LuckPerms 适用的 `uuid <-- --> username` 缓存，当 `/lp user` 使用的是用户名而不是 UUID
* **`uuid`** - a cache of `uuid <-- --> username` used by LuckPerms when usernames are used in the `/lp user` command instead of uuids.
* log - LuckPerms 存储的日志
* **`log`** - the action log stored by LuckPerms
允许的数据类型在上方列出
The allowed storage types are detailed above.

##### 示例
```yaml
split-storage:
  enabled: true
  methods:
    user: mariadb
    group: yaml
    track: yaml
    uuid: mariadb
    log: mariadb
```

___
### `data`
此选项用于指定数据库的存储凭据。
This section is used for specifying credentials used for storage methods.

* address - 数据库的地址，如果使用默认的端口可以不填写，如果使用了特定端口，请使用 `host:port`
* **`address`** - the host to be used for the database. Uses the standard DB engine port by default. If you have a non-default port, specify it here using `host:port`.
* database - LuckPerms 应该使用的数据库
* **`database`** - the database which should be used by LuckPerms
* username - 使用的用户名
* **`username`** - the username to be used
* password - 使用的密码，留空则不使用验证
* **`password`** - the password to be used. Leave empty to use no authentication.


##### 示例
```yaml
data:
  address: localhost
  database: minecraft
  username: root
  password: ''
```

___
### `pool-size`
MySQL 连接池大小。
The size of the MySQL connection pool.
默认为 `10`，应该适合大部分服务器。只有你清楚你在干什么再更改这项设置。
By default this option is set to `10`, which should be fine for most servers. Only change this option if you know what you're doing.
查看[这里](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)了解更多关于连接池大小的信息。
See [here](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing) for more details about pool sizing.

##### 示例
```yaml
data:
  pool-size: 10 # The size of the MySQL connection pool.
```

___
### `sync-minutes`
此选项控制 LuckPerms 多长时间进行一次同步任务。
This option controls how frequently LuckPerms will perform a sync task.
同步任务将会刷新存储中的所有信息，保证插件使用的是最新的数据。
A sync task will refresh all data from the storage, and ensure that the most up-to-date data is being used by the plugin.
这个选项默认关闭，因为大多数的用户都是不需要这个功能的，但是如果你使用远程存储，又没有设置信息服务，那么你可能将其设置为像 3 这样的数值。
This is disabled by default, as most users will not need it. However, if you're using a remote storage type without a messaging service setup, you may wish to set this value to something like 3.
设置为 -1 来完全停用这个任务。
Set to -1 to disable the task completely.

##### 示例
```yaml
data:
  sync-minutes: 3
```

___
### `messaging-service`
设置信息服务。
Settings for the messaging service.
如果开启并且正确配置了，LuckPerms 可以使用消息系统来通知其他连接的服务器更改。使用命令 `/luckperms networksync` 来推送更改，使用这个服务不会存储数据，只是用于消息平台。
If enabled and configured, LuckPerms will use the messaging system to inform other connected servers of changes. Use the command "/luckperms networksync" to push changes. Data is NOT stored using this service. It is only used as a messaging platform.
如果你决定开启这个功能，你应该设置 "sync-minutes" 为 -1，因为没有必要将数据推至数据库。
If you decide to enable this feature, you should set "sync-minutes" to -1, as there is no need for LuckPerms to poll the database for changes.
可用的选项
**Available options:**

* bungee - 使用插件的 messaging channel。必须在所有的子服务器开启才能使用，并且要在 Bungee 安装 LuckPerms。
* **`bungee`** - uses the plugin messaging channels. Must be enabled on all connected servers to work, and you need to have LP installed on your proxy.
* lilypad - 使用 LilyPad 的 pub sub 来推送更改。你需要安装 LilyPad-Connect 插件。
* **`lilypad`** - uses LilyPad's pub sub to push changes. You need to have the LilyPad-Connect plugin installed.
* redis - 使用 Redis 的 pub sub 来推送更改。
* **`redis`** - uses Redis pub sub to push changes.
* none - 啥都没有！
* **`none`** - nothing!

##### 示例
```yaml
messaging-service: none
```

___
### `auto-push-updates`
LuckPerms 是否应该在命令执行后自动推送更改。
If LuckPerms should automatically push updates after a change has been made with a command.

##### 示例
```yaml
auto-push-updates: true
```

___
### `redis`
Redis的设定。
Settings for Redis.

* address - redis 使用的地址，默认使用默认端口（6379），如果你有特定的端口，请使用 `host:port`。
* **`address`** - the host to be used for redis. Uses the standard port by default (6379). If you have a non-default port, specify it here using `host:port`.
* password - 使用 Redis 需要的密码。留空则不使用验证。
* **`password`** - the password to be used. Leave empty to use no authentication.

##### 示例
```yaml
redis:
  enabled: true
  address: localhost
  password: 'passw0rd'
```
