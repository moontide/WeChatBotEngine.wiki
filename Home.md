# 什么是 WeChatBotEngine
WeChatBotEngine 是一个基于微信网页版 HTTP 协议的机器人引擎，引擎自身处理了与微信服务器端的通信，并增加了 Bot 小程序的接口 -- 只要开发自己的 Bot 小程序，然后挂到引擎上就能扩展引擎的能力。

# 如何使用 (适合打算运行 WeChatBotEngine 的人的阅读)
## 准备环境
### 操作系统 | Operating System
目前只在 linux 下运行。其他环境未测试…

### 安装 Java 运行环境 (JRE)
WeChatBotEngine 最低需要 JRE 1.7/7.0 的版本。

### 下载依赖的类库
运行不带第三方 Bot 的 WeChatBotEngine 依赖于下面的类库
* [jackson](http://repo1.maven.org/maven2/com/fasterxml/jackson/core)
* [xom](http://xom.nu)
* [apache commons](http://commons.apache.org)
  * [apache commons configuration2](http://commons.apache.org/proper/commons-configuration) 要下载 2.x 版本的
  * [apache commons io](http://commons.apache.org/proper/commons-io)
  * [apache commons lang3](http://commons.apache.org/proper/commons-lang) 要下载 3.x 版本的
  * [apache commons codec](http://commons.apache.org/proper/commons-codec)
  * [apache commons pool2](http://commons.apache.org/proper/commons-pool)
  * [apache commons dbcp2](http://commons.apache.org/proper/commons-dbcp)
  * [apache commons logging](http://commons.apache.org/proper/commons-logging)
  * [apache commons beanutils](http://commons.apache.org/proper/commons-beanutils)
* [jsoup](https://jsoup.org/download)
* [mysql jdbc driver](http://dev.mysql.com/downloads/connector/j)

如果运行带有第三方 Bot 的 WeChatBotEngine，还需要下载第三方 Bot 依赖的类库，依赖具体哪些类库要问第三方 Bot 的作者。

# 如何开发自己的 Bot (适合软件开发人员阅读) #
