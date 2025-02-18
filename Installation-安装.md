- [使用Overflow转接至LLOneBot登录](#使用overflow转接至llonebot登录)
  - [优缺点](#优缺点)
  - [安装需要的链接](#安装需要的链接)
- [使用签名服务转接至QQ（截止2024/11/14）](#使用签名服务转接至qq截止20241114)
  - [优缺点](#优缺点-1)
  - [安装需要的链接](#安装需要的链接-1)

ArisuBot是一个mirai-console插件。目前仅凭mirai-console自身是几乎无法登录QQ的，解决方法目前有两个：

1. 使用Overflow等中间件转接至OneBot，随后使用OneBot插件、无头客户端等登录QQ；

2. 使用签名服务（插件）连接至QQ；

本文档默认读者能够使用mirai-console，并且会读应用文档。

# 使用Overflow转接至LLOneBot登录

## 优缺点

**优点**：

- 安装简单：Overflow本身打包时附带mirai-console，LLOneBot有一键安装脚本

- 运行稳定：Overflow到mirai-console十分简单，LLOneBot实时跟进QQNT大版本，出错可能小

**缺点**：

- 体积大：Overflow加mirai-console加LLOneBot代表你不得不安装QQNT

## 安装需要的链接

1. 准备Overflow：[Overflow —— 猫猫式 mirai 实现于 Onebot 11](https://mirai.mrxiaom.top/#get-started)

2. 安装本应用：[Releases · rong-xiaoli/ArisuBot](https://github.com/rong-xiaoli/ArisuBot/releases/latest)

3. 准备LLOneBot：[快速开始 | LLOneBot](https://llob.napneko.com/zh-CN/guide/getting-started)

4. 使用WebSocket连接

# 使用签名服务转接至QQ（截止2024/11/14）

## 优缺点

**优点**：

- 体积小：只需mirai-console和几个插件即可运行

- 结构简单：只需维护mirai-console即可

**缺点**：

- 不稳定：协议版本老，风控可能较大

- 配置不确定：需要根据版本设置协议，配置过程复杂

## 安装需要的链接

1. 准备mirai-console：[mirai-console用户使用手册](https://github.com/mamoe/mirai/blob/dev/docs/UserManual.md)

2. 准备QSign：[QSign 9.0.55-9.0.95(公益 API发布) | MiraiForum](https://mirai.mamoe.net/topic/2673/qsign-9-0-55-9-0-95-%E5%85%AC%E7%9B%8A-api%E5%8F%91%E5%B8%83?page=1)

3. 安装本应用：[Releases · rong-xiaoli/ArisuBot](https://github.com/rong-xiaoli/ArisuBot/releases/latest)