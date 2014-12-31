# Quick Server 安装以及版本信息

## 最新版本 0.4.0

## 安装

### 通过 Docker 安装

1.  安装 `Docker`。关于 `Docker`, 请参考 https://www.docker.com/ 。
2.  运行命令: `docker pull chukong/quick-server`。

> **注意** 更详细的信息，参考[[用 Docker 部署 Quick Server]]

### 通过 Shell 脚本安装

1.  从 github 或者 OSChina 下载 Quick Server 源码：
    -   github 仓库:
        `https://github.com/dualface/quickserver.git`
    -   OSChina 镜像仓库：
        `https://git.oschina.net/cheerayhuang/quick-x-server.git`

2.  在源码根目录下运行脚本 `install_ubuntu.sh` 或者 `install_centos.sh` 。

> **注意** 采用脚本安装方式，请自行在 `Linux` 环境下安装 `MySql`。

> **注意** 该脚本依赖于 `dpkg` 包管理或者 `yum` 包管理，目前只支持 `Ubuntu` 以及 `CentOS` 环境。由于 `Debian` 也是采用 `dpkg` 包管理，理论支持 `Debian`，未作测试。
> **注意** 更加详细的内容请参考: [[在 Linux 下通过脚本安装 Quick Server]]

## 版本日志

### 0.4.0
-   升级 Openresty 到1.7.7.x版本。
-   修改了安装脚本 `install_ubuntu.sh`，让用户使用起来更简单。并修正了一些 bug。
    -   现在安装Openresty结束之后，会自动帮助用户在 `/usr/bin` 下创建一个 nginx 的软链接。
    -   所有的 `wget` 命令都加入了 `--no-check-certificate` 选项，避免检查证书时带来验证不过而无法下载的问题。
    -   `status\_quick_server.sh` 会在安装完成后拷贝到 Quick Server 安装目录下。
    -   所有的工具脚本，现在都从 `/opt` 目录下移动到了 Quick Server 的安装目录下。
    -   增加了一个工具脚本 `restart\_nginx_only.sh` 。
    -   `install_ubuntu.sh` 现在可以接收一个参数，用于指定安装目录。
    -   与 Quick Server 相关的 configure 文件，现在会在 `install_ubuntu.sh` 脚本中被自动修改：）
-   支持插件机制。
    -   给框架增加了一些方法， `load` ， `bind` 等等，用于支持载入插件。
    -   提供了两个插件的例子：`RanklistAction` 和 `ChatAction` 。
    -   提供了简单的测试，可以让用户测试并且了解如何使用插件。
-   完善了 `Helloworld` 的 Demo。
    -   包含了一个 `SayHello` 方法用于显示 `{"hello_world": "earth"}` 。
    -   增加两个方法用于调用插件，简单展示如何利用插件机制来完成代码逻辑。
    -   在 `/test` 下的客户端脚本支持 WebSocket 以及 HTTP 两种协议访问 demo 。
-   删除了 `install_mac.sh` 脚本， mac 环境下的安装将在后续的版本支持。
-   其他改动：
    -   更新了 Quick Server wiki。
    -   修复了一个运行用户自定义 lua 代码的 bug ，当部署用户代码时，Quick Server 应当首先创建目标目录。
    -   现在用户代码在 Quick Server 中的目标目录不一定是在 `openresty/server/` 下了，可以通过 `openresty/server/config.lua` 中的 `luaRepoPrefix` 配置到 `openresty` 下的任何目录。
    -   废弃了之前的上传用户自定义 lua 代码的接口。
    -   增加了一个 `pre_condition.sql` 文件，并把 sql 文件都移到了源码目录 `conf/sql` 下, 方便用户在使用的时候快速配置 MySql 。
    -   在 `nginx.conf` 中，不需要再设置 nginx 的用户为 `root` 。
    -   为每一个源代码目录下的子目录增加了 `README.md` 文件。
    -   修改了一些在 `openresty/nginx/` 下的对命令 `nginx` 封装的脚本。

### 0.4.0-rc0
-   新增加了一个接口 `user.session` 用于生成 `session_id` 。
-   根据客户需求，修改了 `RanklistAction` 中大量的接口。
    -   所有的 RankList 的接口都要验证 `session_id` 。
    -   `Add` 接口现在在用户第一次调用的时候，会根据用户提交的 `nickname` 生成一个唯一的 `uid` 用于保存分数。
    -   `uid` 的格式是 `nickname+numbers` 的形式，用于保证唯一。
    -   `score`, `remove`, `getrank` 以及 `getrevrank` 接口需要的 redis 的 key 值都从用户提供的 `uid` 获得。（该 `uid` 由 `Add` 接口生成，见上。）
    -   `GetRevRank` 以及 `GetRank` 现在除了返回排名也能返回分数了。
    -   `AddAction` 现在会返回一个百分比结果，来指示新加的用户的分数在排行榜中的位置。
    -   给修改后的 `RankList` 模块添加了一些测试用例。
-   修正了一个 Bug ， 正确处理 redis 命令的返回值。

### 0.3.9 
-   基于微博平台的用户接口，实现了好友排行榜功能。
-   现在 Quick Server 的每一个接口(除了 `user.login` ) 都要验证 `session_id` 了。
-   修改了一个 `table.length` 的 bug 。

### 0.3.8 
-   实现了一个简单聊天室模块， `ChatAction` 。
    -   `config.lua` 里增加了一个子表用于 `ChatAction` 的配置。
    -   自动给访问聊天室的用户分配频道。
    -   给 `ChatAction` 添加了一些测试用例。
-   优化了 mysql 以及 redis 的初始化 Lua 代码。
-   移除了 `BegingSession` 接口。

### 0.3.7
-   实现用户登录功能，与 cocoachina 网站平台对接。
-   加入了 Session ID 验证机制，每一次 HTTP 接口调用都会进行 Session ID 验证了。每一次基于 WebSocket 的访问，在第一次调用接口时，都会进行 Session ID 验证。
-   改进了用户自定义代码功能，原来的 `/user/codes` 接口将被 `/_server/user/uploadcodes` 接口替代。也就是说，现在的用户自定义代码功能是属于 Quick Server 自带的一个内部服务。`/user/codes` 接口在这一版本还可以使用，但不推荐，将在下一版本正式废弃。
-   其他改进与bug修复：
   -   修正了 Quick Server 中 HTTP 库和 url 库的载入问题。
   -   在 `nginx.conf` 中添加了 DNS 服务器地址配置。
   -   为 Quick Server 新添加了一个脚本工具 `status\_quick\_server.sh` ，可以简单的查看 Quick Server 各进程状态。
   -   增加了两个函数释放 MySql 以及 Redis 链接。现在每个 HTTP 请求以及通过 WebSocket 的调用，在结束后都会主动释放连接。
   -   `server/config.lua` 文件在安装后不再会是字节码的形式，而保留 lua 源码，方便用户配置。
   -   修正了 `functions.lua` 中 `urlencodeChar()` 函数的一个小错误，现在可以正常使用这一函数了。
   -   修改了 `tool/compile_bytes.sh` 中的 luajit 版本号。现在的 luajit 版本是 luajit-2.1.0-alpha ，对应于 OpenResty1.7.2 。
   -   `Ranklist.Add` 接口中的参数 `value` 可以使用 `string` 类型的取值。
   -   `Store.Saveobj` 接口现在返回的 id 不会再带有 "/" 符号，而是用 "-" 代替，方便字符串处理。
   -   修改了 `debug.lua` 中的 `throw()` 方法，把调用 `error()` 函数时的错误等级设置为0，让错误信息更简洁。

### 0.3.6

-   更新 OpenResty 到1.7.2版本。 
-   除了使用 HTTP 协议，现在也可以使用 WebSocket 协议访问用户自定义的代码了。
-   修正了索引维护脚本代码里 `LUA_PATH` 路径。
-   基于 github 的 wiki 完善了中文 Quick Server Wiki文档。
-   Quick Server 现在基于 Docker 发布的是 lua 字节码。并且修改 Ubuntu 下的安装脚本，更正了一些安装错误。

### 0.3.5

-   调整了项目的目录结构，使得部署后的 Quick Server 安装目录更加简洁。
-   集成了`lua-resty-http`库，现在可以使用 `cc.server.http` 或者 `cc.server.url` 来调用这个库了。
-   修正了一些`nginx.conf`中的设置。

### 0.3.1
-   现在，在用户自定义代码的目录结构中一定要有 `actions` 子目录。 
-   允许 HTTP 的返回值除了 JSON 格式的表，还可以是一个字符串。
-   支持 HTTP 接口的 uri 不区分大小写。

### 0.3.0
-   用户自定义功能改进，支持更灵活的用户自定义代码结构，比如子目录。

### 0.2.0
-   通过让用户自己上传 lua 代码的方式，支持用户自定义功能。
-   除了 WebSocket 之外，支持 HTTP 协议调用功能接口。
-   除了使用 shell 脚本，用户还可以选择 Docker 这种新的安装方式。

### 0.1.0
-   基于 mysql 5以及 JSON 格式，支持简单的对象存储。
-   在对象存储中支持索引。
-   基于 Redis 实现了排行榜功能。
-   所有的功能接口都基于 WebSocket。
