## 如何
## How to
切换存储是很简单的。
Switching datastores is easy.

1. 第一，运行 `/luckperms export <file>`
1. Firstly, run `/luckperms export <file>`
2. 接着，完全停止你的服务器
2. Then, stop your server completely.
3. 编辑你的配置文件，更改存储类型
3. Edit your config file and change the storage type.
4. 开启你的服务器，等待数据存储的初始化
4. Now, start your server again. Let the new datastore initialise.
5. 接着，使用 `/luckperms import <file>`
5. Then, run `/luckperms import <file>`
6. 所有的数据已经迁移到新的数据存储中了
6. All of your data should have been moved to the new datastore.

<file> 是你想用来存储/加载的文件的名称，文件位于 LuckPerms 的数据文件夹里。你可以任意命名，只要在 import 命令中正确填写。
\<file\> is the name of the file which you want to save to/load from. The file is located in the LuckPerms data folder. You can name it whatever you like in the import command.

## 备份
## Backups
你可以使用这个特性来备份所有你的 LuckPerms 的数据，只需要运行 export 命令，将文件保存到一个安全的地方。
You can also use this feature to backup all of your LuckPerms data. Just run the export command, and save the file output in a safe place.

## 这是怎么工作的？
## How does it work?
export 命令将所有的数据转换为一串命令，处理后将会重建你的安装，import 命令只是将每个命令运行一遍，这意味着你可以只导出/导入一小部分数据，你删掉不需要的一部分就可以了。
The export command converts all of your data into a list of commands, than when executed, will recreate your existing setup. The import command just runs each command sequentially. This means that you can export/import small parts of your data, by deleting the parts you don't need.

