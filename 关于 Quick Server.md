# 关于 Quick Server

Quick Server 为开发者提供一个稳定可靠，可伸缩的服务端架构，让开发者可以使用 Lua 脚本语言快速完成服务端的功能开发。

主要特征：

-   稳定可靠、经过验证的高性能游戏服务端架构

    基于 [OpenResty](http://openresty.org/) 和 [LuaJIT](http://luajit.org/) 架构，得到了包括 [CloudFlare 等大型机构的应用](http://blog.cloudflare.com/pushing-nginx-to-its-limit-with-lua/)，无论是稳定性还是性能都得到了验证。

    Quick Server 在 OpenResty 之上封装了一个 Lua Server Framework，为开发者创建游戏服务端功能提供了一个容易学习、容易扩展的基础架构。

-   使用 Lua 脚本语言开发服务端功能

    也许您认为在服务端使用 Lua 脚本显得有点不务正业，但 NodeJS 的流行却证明了合适的基础架构可以让一种语言突破原本的应用场景。更何况相比 NodeJS，OpenResty 提供的同步非阻塞编程模型，可以避免写出大量的嵌套 callback，不管是从开发效率还是维护成本上来说都更胜 NodeJS。

    用 Lua 脚本语言开发服务端功能还有一个巨大的好处，那就是可以和使用 Cocos2d-Lua（quick）的客户端共享大量代码。比如数据 Schema 定义、数据对象、游戏逻辑等等，都可以在客户端和服务端之间共享同一份代码。做过网络游戏的同学一定对如何保持客户端和服务端代码在数据接口上的一致头疼过。现在使用 Quick Server，这些问题统统消失不见。

-   支持短连接和长连接，满足从异步网络到实时网络的各种需求

    Quick Server 支持 HTTP 和 WebSocket 两种连接方式，分别对应短连接和长连接，满足了异步和实时网络游戏的需求。

    > WebSocket 是一种通讯协议。在连接时通过 HTTP 协议进行。在客户端和服务端连接成功后，则变成标准的 TCP Socket 通讯。
    >
    > 而相比自己实现 TCP Socket，WebSocket 已经内部处理了数据包的拼合、拆分等问题，极大简化了服务端底层的复杂度。而在传输性能、带宽消耗上，WebSocket 相比传统 TCP Socket 没有任何区别。

-   支持插件机制，使用第三方插件加快功能开发

    Quick Server 支持插件机制，开发者可以使用成熟的第三方插件来加快服务端功能开发。未来 quick 团队也将提供插件仓库，让开发者可以分享各种有用的插件。

-   支持 Docker 容器部署，轻松实现性能扩展

    由于 Quick Server 支持使用 Docker 进行容器部署，所以在需要做性能扩展时，简单几行命令即可完成，极大的降低了运营难度。

<br />

## 支持

**E-mail**: qiyu.huang#chukong-inc.com

