Welcome to the MultiHarvest wiki!
# MultiHarvest 插件 Wiki（中英双版本）

# MultiHarvest Plugin Wiki (Bilingual Version)

## 插件介绍（Plugin Introduction）

MultiHarvest 是一款为 Minecraft 服务器设计的功能丰富的插件，主要提供自动砍树和连锁挖矿功能，旨在提升玩家收集资源的效率。插件支持多种配置选项，可根据服务器需求灵活调整，同时具备完善的权限控制、通知系统和统计功能。

MultiHarvest is a feature-rich plugin designed for Minecraft servers, primarily offering auto tree chopping and chain mining functions to enhance players' resource collection efficiency. It supports various configuration options for flexible adjustment according to server needs, along with comprehensive permission control, notification system, and statistics function.

## 安装方法（Installation）



1.  确保你的服务器版本符合插件兼容要求（最低支持 Minecraft 1.13+，最佳兼容版本为 1.16-1.20）。

    Ensure your server version meets the plugin's compatibility requirements (minimum support for Minecraft 1.13+, optimal compatibility with versions 1.16-1.20).

2.  下载 MultiHarvest 插件的 JAR 文件。

    Download the JAR file of the MultiHarvest plugin.

3.  将 JAR 文件放入服务器的 `plugins` 文件夹中。

    Place the JAR file into the `plugins` folder of the server.



```
\# 示例命令（适用于Linux服务器）

cp MultiHarvest.jar /path/to/your/server/plugins/
```



1.  重启服务器，插件会自动生成默认配置文件。

    Restart the server, and the plugin will automatically generate default configuration files.



```
\# 示例重启命令

java -jar spigot.jar --restart
```



1.  如需修改配置，可在修改后使用 `/mh reload` 命令重新加载配置。

    If you need to modify the configuration, use the `/mh reload` command to reload the configuration after making changes.

## 主要功能（Main Features）

### 自动砍树（Auto Tree Chop）



*   **工具要求**：必须使用斧子才能触发该功能。

    **Tool Requirement**: An axe must be used to trigger this function.

*   **树木检测**：支持所有原版树木类型，包括金合欢树等带分支的树木。

    **Tree Detection**: Supports all vanilla tree types, including acacia trees and other trees with branches.

*   **树叶处理**：可配置是否自动清理树叶。

    **Leaf Handling**: Configurable option to automatically clear leaves.

*   **根部检测**：只有从树的底部开始砍才会触发自动砍树功能。

    **Root Detection**: The auto tree chopping function is only triggered when chopping from the bottom of the tree.

*   **掉落物收集**：所有掉落物会被归集到第一个被破坏的方块附近。

    **Drop Collection**: All drops will be collected near the first broken block.

### 连锁挖矿（Chain Mining）



*   **工具要求**：必须使用镐子才能触发该功能。

    **Tool Requirement**: A pickaxe must be used to trigger this function.

*   **矿石支持**：支持所有原版矿石，包括深层矿石和下界矿石。

    **Ore Support**: Supports all vanilla ores, including deepslate ores and nether ores.

*   **掉落物处理**：正确生成矿石掉落物，不会丢失资源。

    **Drop Handling**: Correctly generates ore drops without resource loss.

*   **掉落物收集**：所有掉落物会被归集到第一个被破坏的方块附近。

    **Drop Collection**: All drops will be collected near the first broken block.

### 使用限制（Usage Restrictions）



*   **冷却时间**：可为普通玩家和 VIP 玩家设置不同的冷却时间。

    **Cooldown Time**: Different cooldown times can be set for regular players and VIP players.

*   **使用次数**：可限制每日使用次数，VIP 玩家可设置更高的限制。

    **Usage Count**: Daily usage limits can be set, with higher limits for VIP players.

*   **权限控制**：支持多种权限节点，可精细控制玩家权限。

    **Permission Control**: Supports multiple permission nodes for fine-grained control of player permissions.

*   **世界限制**：可配置在哪些世界启用或禁用功能（支持白名单 / 黑名单模式）。

    **World Restrictions**: Can configure which worlds to enable or disable functions (supports whitelist/blacklist mode).

### 通知系统（Notification System）



*   **多种通知方式**：支持聊天框、动作栏和 Boss 栏三种通知方式。

    **Multiple Notification Methods**: Supports three notification methods: chat box, action bar, and Boss bar.

*   **剩余次数提醒**：会向玩家显示剩余的砍树或挖矿次数。

    **Remaining Count Reminder**: Displays the remaining number of tree chopping or mining uses to players.

*   **通知配置**：可配置是否总是显示通知。

    **Notification Configuration**: Configurable whether to always display notifications.

### 统计系统（Statistics System）



*   **使用统计**：记录玩家砍伐的树木和挖掘的矿石数量。

    **Usage Statistics**: Records the number of trees cut and ores mined by players.

*   **方块类型统计**：详细记录每种方块类型的破坏数量。

    **Block Type Statistics**: Detailed records of the number of each block type destroyed.

*   **自动保存**：定期自动保存统计数据。

    **Auto-save**: Automatically saves statistical data regularly.

### 工具耐久度管理（Tool Durability Management）



*   **减少消耗**：可配置减少工具耐久度消耗。

    **Reduced Consumption**: Configurable to reduce tool durability consumption.

*   **消耗因子**：可调整耐久度消耗的比例。

    **Consumption Factor**: The ratio of durability consumption can be adjusted.

## 命令系统（Command System）

### 基本命令（Basic Commands）



| 命令                | 描述                                          |
| ----------------- | ------------------------------------------- |
| `/mh`             | 打开主菜单                                       |
| `/mh toggle tree` | 切换自动砍树功能                                    |
| `/mh toggle mine` | 切换连锁挖矿功能                                    |
| `/mh stats`       | 查看采集统计                                      |
| `/mh limits`      | 查看使用次数限制                                    |
| `/mh lang <语言代码>` | 切换语言（如 `/mh lang zh_CN` 或 `/mh lang en_US`） |



| Command                    | Description                                                  |
| -------------------------- | ------------------------------------------------------------ |
| `/mh`                      | Open the main menu                                           |
| `/mh toggle tree`          | Toggle auto tree chopping function                           |
| `/mh toggle mine`          | Toggle chain mining function                                 |
| `/mh stats`                | View collection statistics                                   |
| `/mh limits`               | View usage count limits                                      |
| `/mh lang <language code>` | Switch language (e.g., `/mh lang zh_CN` or `/mh lang en_US`) |

### 管理员命令（Admin Commands）



| 命令                       | 描述            |
| ------------------------ | ------------- |
| `/mh reload`             | 重新加载配置        |
| `/mh world`              | 打开世界控制 GUI    |
| `/mh world list`         | 列出所有世界及其状态    |
| `/mh world toggle <世界名>` | 切换指定世界的功能状态   |
| `/mh world mode`         | 切换白名单 / 黑名单模式 |



| Command                         | Description                                    |
| ------------------------------- | ---------------------------------------------- |
| `/mh reload`                    | Reload configuration                           |
| `/mh world`                     | Open world control GUI                         |
| `/mh world list`                | List all worlds and their statuses             |
| `/mh world toggle <world name>` | Toggle function status for the specified world |
| `/mh world mode`                | Switch between whitelist/blacklist mode        |

## 配置选项（Configuration Options）

配置文件位于 `plugins/MultiHarvest/config.yml`，主要包含以下配置项：

The configuration file is located at `plugins/MultiHarvest/config.yml` and mainly includes the following configuration items:



```
\# 语言设置

\# Language settings

language:

&#x20; default: zh\_CN # 默认语言，可选值: zh\_CN, en\_US

&#x20;                \# Default language, available options: zh\_CN, en\_US

\# 冷却时间设置（秒）

\# Cooldown settings (seconds)

cooldown:

&#x20; normal: 5 # 普通玩家冷却时间

&#x20;           \# Cooldown time for regular players

&#x20; vip: 2 # VIP玩家冷却时间

&#x20;        \# Cooldown time for VIP players
```



*   **语言设置**：可设置默认语言（zh\_CN 或 en\_US）。

    **Language Settings**: Can set the default language (zh\_CN or en\_US).

*   **冷却时间设置**：为普通玩家和 VIP 玩家分别设置冷却时间（单位：秒）。

    **Cooldown Time Settings**: Set cooldown times for regular players and VIP players respectively (unit: seconds).

*   **最大处理方块数限制**：设置单次自动砍树和连锁挖矿最大处理的方块数。

    **Maximum Processed Blocks Limit**: Set the maximum number of blocks processed in a single auto tree chopping or chain mining.

*   **使用次数限制**：可启用每日使用次数限制，为普通玩家和 VIP 玩家设置不同次数，同时可配置次数提醒方式。

    **Usage Count Limits**: Can enable daily usage count limits, set different counts for regular players and VIP players, and configure the count reminder method.

*   **世界设置**：配置在哪些世界启用功能，以及是否采用白名单模式。

    **World Settings**: Configure which worlds to enable functions and whether to adopt whitelist mode.



```
\# 世界设置

\# World settings

worlds:

&#x20; enabled-worlds:

&#x20; \- world

&#x20; \- world\_nether

&#x20; \- world\_the\_end

&#x20; \# 如果为true，则只有列表中的世界可以使用功能；如果为false，则列表中的世界不能使用功能

&#x20; \# If true, only worlds in the list can use the features; if false, worlds in the list cannot use the features

&#x20; whitelist-mode: true
```



*   **功能设置**：对自动砍树和连锁挖矿功能进行详细配置，如是否需要特定工具、是否清理树叶、是否收集掉落物等。

    **Function Settings**: Detailed configuration for auto tree chopping and chain mining functions, such as whether specific tools are needed, whether to clear leaves, whether to collect drops, etc.

*   **方块类型配置**：设置可自动砍伐的树木方块类型、树叶方块类型以及可连锁挖掘的矿石方块类型。

    **Block Type Configuration**: Set the types of tree blocks that can be automatically chopped, leaf block types, and ore block types that can be chain mined.

*   **效果设置**：配置是否显示粒子效果和播放音效。

    **Effect Settings**: Configure whether to display particle effects and play sound effects.

*   **工具耐久度设置**：设置是否减少耐久度消耗以及消耗因子。

    **Tool Durability Settings**: Set whether to reduce durability consumption and the consumption factor.

*   **统计设置**：配置是否启用统计功能、是否自动保存统计数据以及自动保存间隔。

    **Statistics Settings**: Configure whether to enable the statistics function, whether to automatically save statistical data, and the auto-save interval.

## 权限节点（Permission Nodes）



| 权限节点                            | 描述                       | 默认值   |
| ------------------------------- | ------------------------ | ----- |
| multiharvest.use                | 使用插件的基本权限                | true  |
| multiharvest.tree               | 允许使用自动砍树功能               | true  |
| multiharvest.mine               | 允许使用连锁挖矿功能               | true  |
| multiharvest.admin              | 管理员权限，可以修改配置             | op    |
| multiharvest.vip                | VIP 权限，享有更短的冷却时间和更多的使用次数 | false |
| multiharvest.infinitydurability | 无限耐久度权限，工具不会损坏           | false |
| multiharvest.unlimited.tree     | 无限制使用自动砍树功能，不受每日次数限制     | false |
| multiharvest.unlimited.mine     | 无限制使用连锁挖矿功能，不受每日次数限制     | false |
| multiharvest.unlimited.all      | 无限制使用所有功能，不受每日次数限制       | false |



| Permission Node                 | Description                                                         | Default Value |
| ------------------------------- | ------------------------------------------------------------------- | ------------- |
| multiharvest.use                | Basic permission to use the plugin                                  | true          |
| multiharvest.tree               | Allow using the auto tree chopping function                         | true          |
| multiharvest.mine               | Allow using the chain mining function                               | true          |
| multiharvest.admin              | Admin permission to modify configurations                           | op            |
| multiharvest.vip                | VIP permission with shorter cooldown and more usage counts          | false         |
| multiharvest.infinitydurability | Infinite durability permission, tools won't be damaged              | false         |
| multiharvest.unlimited.tree     | Unlimited use of auto tree chopping, not restricted by daily counts | false         |
| multiharvest.unlimited.mine     | Unlimited use of chain mining, not restricted by daily counts       | false         |
| multiharvest.unlimited.all      | Unlimited use of all functions, not restricted by daily counts      | false         |

## 兼容性（Compatibility）



*   **最低兼容版本**：Minecraft 1.13+

    **Minimum Compatible Version**: Minecraft 1.13+

*   **最佳兼容版本**：Minecraft 1.16-1.20

    **Best Compatible Version**: Minecraft 1.16-1.20

*   **API 依赖**：Bukkit/Spigot API

    **API Dependencies**: Bukkit/Spigot API

*   未使用 NMS 代码，提高了跨版本兼容性。

    No NMS code is used, improving cross-version compatibility.

## 已知问题（Known Issues）



*   暂不支持 mod 添加的自定义树木与矿石。

    Currently does not support custom trees and ores added by mods.

*   在极端情况下，可能会出现树叶清理延迟的问题。

    In extreme cases, there may be a delay in leaf cleaning.

如发现其他问题，请在 GitHub 仓库提交 Issue 进行反馈。

If other issues are found, please submit an Issue in the GitHub repository for feedback.

## 常见问题（FAQ）

### 如何解决控制台中文乱码问题？

如果控制台无法正常显示中文，可以在服务器启动脚本（如 `start.bat` 或 `start.sh`）中添加编码设置：

If the console cannot display Chinese properly, you can add encoding settings to the server startup script (e.g., `start.bat` or `start.sh`):

对于 Windows 系统（`start.bat`）：

For Windows systems (`start.bat`):



```
chcp 65001

java -Dfile.encoding=UTF-8 -jar spigot.jar
```

对于 Linux 系统（`start.sh`）：

For Linux systems (`start.sh`):



```
\#!/bin/bash

export LANG=en\_US.UTF-8

java -Dfile.encoding=UTF-8 -jar spigot.jar
```

### 如何迁移配置文件到新版本？



1.  备份旧版本的 `config.yml` 文件

    Backup the old version of the `config.yml` file

2.  安装新版本插件并启动一次，生成新的配置文件

    Install the new version of the plugin and start it once to generate a new configuration file

3.  手动对比并迁移配置项到新的 `config.yml` 中

    Manually compare and migrate configuration items to the new `config.yml`

4.  使用 `/mh reload` 命令重新加载配置

    Use the `/mh reload` command to reload the configuration

> （注：文档部分内容可能由 AI 生成）
