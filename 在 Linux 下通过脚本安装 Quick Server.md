# 在 Linux下通过脚本安装 Quick Server

## 从 Git 获取源代码
从 github 或者 OSChina 下载 Quick Server 源码：

github:
https://github.com/dualface/quickserver.git

在 OSChina 有镜像仓库：
https://git.oschina.net/cheerayhuang/quick-x-server.git

## 运行安装脚本
> **注意** 接下来的步骤中，一些与个人配置相关的部分（比如安装路径），请根据自己的安装情况进行修改。

> **注意** 用于示例的 Linux 环境如下： `Ubunutu 14.10, 3.13.0-24-generic x86_64 GNU/Linux` 。

笔者将代码放到 `/home/ch/work/quick_server` 目录下, 执行安装脚本如下：
```shell
sudo /home/ch/work/quick_server/install_ubuntu.sh /opt/qs
```
上述命令行中的 `/opt/qs` 是安装脚本带的一个参数，用于指定 Quick Server 的安装路径。如果不给任何参数，那么安装脚本将会指定一个默认值 `/opt/quick_server` 。

执行安装脚本需要 root 权限，请使用 root 用户执行脚本或者使用 `sudo` 命令获得 root 权限执行脚本。

脚本全部正确执行完毕之后，会提示 `DONE` 。表示你可以进入下一个步骤了。

##安装 Mysql

安装脚本并没有安装 MySql ，需要用户自行安装。

在 Ubuntu 下可以利用 `apt-get` 直接进行安装：
```shell
sudo apt-get install mysql-server
```

> **注意** 在 CentOS 环境下用 `yum` 直接进行安装。

在安装的过程中，会提示你输入 MySql 的 **root** 用户的密码。建议给 root 用户设置一个密码。

如果在安装过程中遇到问题，最大可能是与之前安装的 MySql 版本的配置有冲突，建议大家把 `/var/lib/mysql` 目录删除之后再试。

## 配置 MySql

在 Quick Server 的源代码目录下的 `conf/sql` 目录，有两个写好的 `.sql文本文件` 。用于配置安装好的 MySql ，为 Quick Server   搭建基本的数据环境。

假设笔者的 MySql 的 root 用户的密码为123456，接下来首先导入 `pre_condition.sql` :
```shell
mysql -u root -p123456 < /home/ch/work/quick_server/conf/sql/pre_condition.sql
```

`pre_condition.sql` 文件主要是创建了一个数据库和一个MySql的用户 (因此需要 root 用户来执行这个文件中的 Sql )， 在这里是 `test` ，密码是123456，用户可以根据自己情况修改。如果执行正确，不会有任何错误提示信息。

接下来导入 `base.sql` ： 
```shell
mysql -u test -p123456 < /home/ch/work/quick_server/conf/sql/base.sql
```

`base.sql` 文件主要是创建基本的数据表。**不建议用户自行修改 `base.sql`** 。

更多关于 MySql 的 Sql 语法，请参考:
http://dev.mysql.com/doc/refman/5.5/en/sql-syntax.html

## 启动 Quick Server

上述步骤完成之后，现在可以启动 Quick Server 了。

进入 Quick Server 的安装目录，在这里是上面指定的 `/opt/qs` 。

然后用 root 权限执行启动脚本：
```shell
sudo ./start_quick_server.sh
```

启动之后，可以使用 `status_quick_server.sh` 查看 Quick Server 相关的进程的状态:
```shell
./status_quick_server.sh
```

## Hello World

这里将采用两种方式运行一个小的示例，让 Quick Server 响应 `hello_world` 请求。

### 用HTTP协议调用 Quick Server 接口
首先用户可以进入 Quick Server 的源代码目录。

进入 `test/` 目录：
```shell
cd test/
```

访问 `session` 功能接口，获得一个 `session_id` ：
```shell
sh ./user_login/local_test.sh
```

> **注意** 更详细的获取 `session_id` 的接口，请参考：[Quick-Server获取session_id](https://github.com/dualface/quickserver/wiki/Quick-Server%E8%8E%B7%E5%8F%96session_id)

接下来进入 `test` 目录下的 `helloworld/` 目录：
```shell
cd helloworld
```

修改一下 `helloworld` 目录下的 `local_teest.sh` 的脚本，用上面得到的 `session_id` 替换脚本中 curl 发送的 HTTP 请求参数里的 `session_id` ,然后执行:
```shell
sh ./local_test.sh
```

> **注意** 这个简单的测试脚本只包含一条 `curl` 语句，实际是访问了 Quick Server 的 `_server/helloword/sayhello` 接口。

应该就可以看到 JSON 形式的返回结果：
```JSON
{"hello_world":"earth"}
```

### 用 WebSocket 方式调用 Quick Server 接口

与使用 HTTP 方式访一样，需要先得到一个 `session_id` ，参见上面的说明。

> **注意** 更详细的获取 `session_id` 的接口，请参考：[[ Quick Server 获取 session_id ]]

接下来一样进入 `test` 目录下的 `helloworld/` 目录：
```shell
cd helloworld
```

WebSocket 的方式，采用 JSON 作为数据交换协议。采用 js 写的一个简单程序作为客户端。打开文件 `local_test.html` ，可以看到 JSON  格式的数据结构如下： 
```JSON
{
        "action": "HelloWorld.sayhello", 
        "name" : "earth",
        "session_id": "3b2eb52af36f6d06b2f6aeb5e416875c"
}
```

> **注意** 与 HTTP 利用 `uri` 进行接口的路由与定位不同，在这里，Quick Server 是利用了 WebSocket 的 JSON 格式的数据包中的一个字段 `action` 来进行接口的路由与定位的。

> **注意** WebSocket 的封包格式当然也可以是除了 JSON 之外的其他格式，现在 Quick Server 只支持 **JSON** 。

然后可以使用一个浏览器打开 `local_test.html` 文件，点击 SayHello 按钮。一样可以看到 Quick Server 返回的结果：
```JSON
{"hello_world":"earth"}
```