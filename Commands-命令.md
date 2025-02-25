- [命令解释及样例](#命令解释及样例)
- [命令](#命令)
  - [AutoAccept](#autoaccept)
  - [Broadcast](#broadcast)
  - [DailyFortune](#dailyfortune)
  - [DailySign](#dailysign)
  - [EmergencyStop](#emergencystop)
  - [Management](#management)
  - [PicturePlugin](#pictureplugin)
  - [HellDiversHelper](#helldivershelper)
  - [Osu](#osu)
  - [Ping](#ping)
  - [PokeReact](#pokereact)

# 命令解释及样例

ArisuBot使用了mirai自带的命令系统进行命令的解析响应。注册的命令会在`/help`中显示。mirai的命令系统有三种命令：`RawCommand`，`CompositeCommand`，`SimpleCommand`。

每个根命令可以有多个别名，每个子命令也可以有多个别名。一般而言，如果根命令有子命令，那么其根命令就会是不可用的。

> 举例：
> 
> `/broadcast` 有子命令`message`，`confirm`和`cancel`，但是`/broadcast`本身是不可以执行的。
> 
> 与此同时，`/broadcast message`与`/广播 message`是同义的。

对于某些命令，其命令前缀是可以省略的，这个前缀是由mirai框架的CommandPrefix控制的。

> 举例：
> 
> `/fortune`与`fortune`是同义的。

对于命令的参数，必填参数用小括号包裹`()`表示，可选参数使用中括号包裹`[]`表示，枚举型参数（只能在选定的几个值中填写）使用大括号包裹`{}`表示。

> 举例：
> 
> - `/osu bind (arg1) [arg2] ...`代表`/osu bind`这个命令参数至少有一个，可以写多个参数。
> 
> - `/setu [arg1, arg2, arg3, ...]`代表`/setu`这个命令可以有多个参数，但也可以无参数调用。
> 
> - `/osusig setSameBackgroundColor {true|false}`代表`/osusig setSameBackgroundColor`这个命令参数可以且只能是`true`或者`false`。

对于ArisuBot，每个插件的命令如下所列：

# 命令

## AutoAccept

| `/AutoAccept`命令      | 别名  | 解释           |
| -------------------- | --- | ------------ |
| `/AutoAccept status` |     | 显示目前自动接受好友状态 |
| `/AutoAccept switch` |     | 切换自动接受好友开关   |

## Broadcast

根命令别名：`广播`

| `/broadcast`命令                            | 别名  | 参数含义                                 | 解释       |
| ----------------------------------------- | --- | ------------------------------------ | -------- |
| `/broadcast message [arg1,arg2,arg3,...]` |     | 广播消息。将所有的参数之间加上空行就是最终效果。在命令执行后有一次预览。 | 更改广播消息   |
| `/broadcast confirm`                      |     |                                      | 确认发送广播消息 |
| `/broadcast cancel`                       |     |                                      | 清空广播消息   |

## DailyFortune

根命令别名：`fortune`，`yunshi`，`今日运势`，`jrys`

| `/fortune`命令 | 别名  | 解释     |
| ------------ | --- | ------ |
| `/fortune`   |     | 获取今日运势 |

## DailySign

根命令别名：`sign`，`qd`

| `/sign`命令 | 别名  | 解释   |
| --------- | --- | ---- |
| `/sign`   |     | 每日签到 |

## EmergencyStop

根命令别名：`停止`，`estop`

| `/EmergencyStop`命令      | 别名  | 解释       |
| ----------------------- | --- | -------- |
| `/EmergencyStop switch` |     | 切换紧急停止状态 |
| `/EmergencyStop status` |     | 获取当前停止状态 |

## Management

根命令别名：`管理`

| `/manage`命令       | 别名  | 解释       | 参数           |
| ----------------- | --- | -------- | ------------ |
| `/manage enable`  |     | 开启某个特定插件 | targetPlugin |
| `/manage disable` |     | 关闭某个特定插件 | targetPlugin |

## PicturePlugin

前缀可省略

| `/setu`命令                    | 别名  | 参数                                                                                                       | 解释                      |
| ---------------------------- | --- | -------------------------------------------------------------------------------------------------------- | ----------------------- |
| `/setu [tag1,tag2,tag3,...]` |     | tag。每个tag使用空格切分。如果tag中有空格，请使用英文双引号包裹。<br/>例：`/setu "Blue Archive" 爱丽丝 日鞠`的tag有：`Blue Archive`,`爱丽丝`，`日鞠` | 搜索涩图，使用英文双引号包裹用以搜索单个tag |

## HellDiversHelper

根命令别名：`/hd2`

| `/helldivers`命令      | 别名                | 解释            |
| -------------------- | ----------------- | ------------- |
| `/helldivers notice` | `/helldivers 通知`  | 获取来自超级地球的通知   |
| `/helldivers info`   | `/helldivers 信息`  | 获取当前在线人数和影响因数 |
| `/helldivers stats`  | `/helldivers 统计`  | 获取目前为止的潜兵们的统计 |
| `/helldivers dss`    | `/helldivers 空间站` | 获取当前空间站信息     |

## Osu

| `/osu`命令                      | 别名  | 参数                 | 解释              |
| ----------------------------- | --- | ------------------ | --------------- |
| `/osu bind (arg1) [arg2] ...` |     | 所有参数以空格连接后，作为osu昵称 | 绑定osu昵称至当前QQ号   |
| `/osu name`                   |     |                    | 查询当前绑定的osu昵称    |
| `/osu del`                    |     |                    | 从数据中移除你的信息，包括设置 |

根命令别名：`/sig`

| `/osusig`命令                                        | 别名                                                                                    | 参数                                                  | 解释                |
| -------------------------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------- | ----------------- |
| `/osusig help`                                     |                                                                                       |                                                     | 获取`/osusig`子命令的帮助 |
| `/osusig setBackground (Color)`                    | `/osusig sbg`<br/>`/osusig 背景`                                                        | 背景颜色，包括黑色，蓝色，淡蓝色，草绿色，橙色，粉色，紫色，紫红色，红色，黄色             | 设置名片背景颜色          |
| `/osusig setGameMode (GameMode)`                   | `/osusig sgm`<br/>`/osusig 模式`                                                        | 游戏模式，包括接果，弹琴，标准，太鼓                                  | 设置游戏模式            |
| `/osusig setPPShowMode {不显示\|替换等级\|acc之后\|rank之后}` | `/osusig sPPsm`<br/>`/osusig PP`<br/>`/osusig PP显示模式`                                 | PP显示模式，包括：<br/>不显示，<br/>替换等级，<br/>acc之后，<br/>rank之后 | 设置PP的显示模式         |
| `/osusig setExpVisible {true\|false}`              | `/osusig sev`<br/>`/osusig exp`<br/>`/osusig 经验`<br/>`/osusig 经验条`<br/>`/osusig 显示经验` | true或false                                          | 设置是否显示经验条         |
| `/osusig setSameBackgroundColor {true\|false}`     | `/osusig ssbc`<br/>`/osusig 经验条背景同色`<br/>`/osusig 同色`<br/>`/osusig 经验条同色`             | true或false                                          | 设置经验条颜色是否与背景颜色相同  |
| `/osusig get`                                      | `/osusig pic`                                                                         |                                                     | 获取osu!sig名片       |

## Ping

前缀可省略

| `/ping`命令 | 别名  | 解释                         |
| --------- | --- | -------------------------- |
| `/ping`   |     | 返回`Pong!`，这个命令用于检测机器人是否在线。 |

## PokeReact

根命令别名：`戳一戳`

| `/poke`命令 | 别名  | 解释                         |
| --------- | --- | -------------------------- |
| `/poke`   |     | 戳一戳，这个命令可以让电脑端也可以对机器人使用戳一戳 |

## Pet

根命令别名：`petpet`，`摸`

前缀可省略

| `/pet`命令        | 别名  | 参数        | 解释                       |
| --------------- | --- | --------- | ------------------------ |
| `/pet @someone` |     | 使用@提及某人   | 使用@提及某人以获取摸头动图           |
| `/pet [QQID]`   |     | （可空参数）QQ号 | 使用QQ号获取其摸头动图，参数为空获取自己的动图 |
