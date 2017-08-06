你曾经经历过想要找到某条命令或某种特性的使用权限，但找不到作者提供的帮助文档这种情况吗？

可能作者提供的帮助文档过期了，或是内含的信息不正确。可能你想要修复玩家没有正确权限的问题，或是仅仅是对插件所检查的权限感兴趣……

权限检查系统能够让你监视一段时间内的权限检查操作！😄 

## 如何使用本系统
指令的使用方法如下：

### `/lp verbose <on|record|off|paste> [filter]`
第一个参数会启用/禁用本系统，第二个参数设置权限筛选器。

| 选项   | 描述 |
|----------|-------------|
| `on`     | 启用本系统，并且在设置的筛选权限被检查时会发消息提示您。|
| `record` | 与“on”的作用相同，但是您的聊天框不会收到提醒。 |
| `off`    | 会禁用本系统，清除内存中所有的存储记忆。|
| `paste`  | 与“off”的作用相同，但是会将最先的500个结果上传到一个网页上，然后提供给你一个链接。 |

#### 筛选器
The filter is an expression used to match permission entries, and ignore entries you don't need. It could just be a player name, or much more advanced.

A filter string will match the start of the permission being checked, or the users full name. You can use `&` (and), `|` (or), and `!` (not / negate) to setup expressions. Parenthesis `(  )` are also supported.

##### Some examples
* `Luck & (essentials | worldedit)` - Matches any checks made against "Luck" that start with "essentials" or "worldedit"
* `Luck & !anticheat` - Matches any checks made against "Luck" that do not start with "anticheat"
* `anticheat & !anticheat.check` - Matches checks on all users starting with "anticheat" but not starting with "anticheat.check"

## Example
I ran `/lp verbose record Luck & minecraft`, which enabled the system, and made it match any checks against "Luck" that start with "minecraft".

I then ran the `/help` command (to generate some permission checks), followed by `/lp verbose paste`.

The plugin then uploaded the results, and returned this link. [`https://git.io/vDUba`](https://git.io/vDUba)

If you take a look at the link, you'll see the results of the check. 😄 

Under metadata, you can see some data about the check. You'll notice that `Count: 58 / 72`. This means that during the checking period, 72 permissions were checked, and 58 matched the filter. The results of each of those checks are also shown.






