- [命令解释及样例](#命令解释及样例)
- [命令](#命令)
  - [AutoAccept](#autoaccept)
  - [Broadcast](#broadcast)
  - [DailyFortune](#dailyfortune)
  - [DailySign](#dailysign)
  - [EmergencyStop](#emergencystop)
  - [Management](#management)
  - [PicturePlugin](#pictureplugin)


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

对于ArisuBot，每个插件的命令如下所列：

# 命令

## AutoAccept

| `/AutoAccept`命令      | 别名  | 解释           | 参数  |
| -------------------- | --- | ------------ | --- |
| `/AutoAccept status` |     | 显示目前自动接受好友状态 |     |
| `/AutoAccept switch` |     | 切换自动接受好友开关   |     |

## Broadcast

根命令别名：`广播`

| `/broadcast`命令       | 别名  | 解释       | 参数                     |
| -------------------- | --- | -------- | ---------------------- |
| `/broadcast message` |     | 更改广播消息   | [arg1, arg2, arg3,...] |
| `/broadcast confirm` |     | 确认发送广播消息 |                        |
| `/broadcast cancel`  |     | 清空广播消息   |                        |

## DailyFortune

根命令别名：`fortune`，`yunshi`，`今日运势`，`jrys`

| `/fortune`命令 | 别名  | 解释     | 参数  |
| ------------ | --- | ------ | --- |
| `/fortune`   |     | 获取今日运势 |     |

## DailySign

根命令别名：`sign`，`qd`

| `/sign`命令 | 别名  | 解释   | 数   |
| --------- | --- | ---- | --- |
| `/sign`   |     | 每日签到 |     |

## EmergencyStop

根命令别名：`停止`，`estop`

| `/EmergencyStop`命令      | 别名  | 解释       | 参数  |
| ----------------------- | --- | -------- | --- |
| `/EmergencyStop switch` |     | 切换紧急停止状态 |     |
| `/EmergencyStop status` |     | 获取当前停止状态 |     |

## Management

根命令别名：`管理`

| `/manage`命令       | 别名  | 解释       | 参数           |
| ----------------- | --- | -------- | ------------ |
| `/manage enable`  |     | 开启某个特定插件 | targetPlugin |
| `/manage disable` |     | 关闭某个特定插件 | targetPlugin |

## PicturePlugin

前缀可省略

| `/setu`命令 | 别名  | 解释                      | 参数                   |
| --------- | --- | ----------------------- | -------------------- |
| `/setu`   |     | 搜索涩图，使用英文双引号包裹用以搜索单个tag | [tag1,tag2,tag3,...] |
|           |     |                         |                      |
