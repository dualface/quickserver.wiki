# 用 Docker 部署 Quick Server

## 安装 Docker

在 Ubuntu 上安装 `Docker` ，可以参考 https://docs.docker.com/installation/ubuntulinux/

Windows 请参考 https://docs.docker.com/installation/windows/

MacOS 请参考 https://docs.docker.com/installation/mac/

> **注意** 强烈建议您在 Linux 环境配置 `Docker` 环境。对于 Windows 以及 Mac OS 操作系统，`Docker` 是利用虚拟机进行支持的。

## 拉取 Quick Server 镜像

```shell
docker pull chukong/quick-server
```

拉取完成之后，通过命令 

```shell
docker images
```
可以获得拉取的镜像 ID，是一串无规律的字符串，比如 e5d1037c5e99。

## 建立容器运行镜像

需要注意的是在运行这个 `Docker` 镜像的时候，应该把 `Docker` 容器的端口与云服务器端口映射绑定。使用 `docker run` 的 `-p`  参数。

假如我的服务器的外网 IP 是115.28.86.110， 那么在启动这个镜像容器的时候应这样：
```shell
docker run -p 115.28.86.110:9000:9000 -t -i e5d1037 /bin/bash
```
这样就把容器内的端口9000与云主机的端口9000绑定起来，当有外部请求访问9000端口的时候，容器内运行的服务会在9000端口收到请求。
上面命令的参数 `-t` 和 `-i` 会使你运行shell进入到容器内部交互。
> **注意** 更多细节可以使用 `docker run --help` 命令查看。

## 在容器内运行 Quick Server

执行以下命令：

```shell
cd /opt
./start_quick_server.sh
```

如果要停止运行 Quick Server ，在 `/opt` 目录下执行 
```shell
./stop_quick_server.sh
```

## Hello World

这里将采用两种方式运行一个小的示例，让 Quick Server 响应 `hello_world` 请求。

### 用 HTTP 协议调用 Quick Server 接口
首先用户可以返回 Quick Server 的源代码目录。

进入 `test/` 目录：
```shell
cd test/
```

访问 `session` 功能接口，获得一个 `session_id` ：
```shell
sh ./user_login/local_test.sh
```

> **注意** 更详细的获取session_id的接口，请参考：[[Quick Server 获取 session_id]]

接下来进入test目录下的 `helloworld/` 目录：
```shell
cd helloworld
```


修改一下 `helloworld` 目录下的 `local_test.sh` 的脚本，用上面得到的 `session_id` 替换脚本中 `curl` 发送 HTTP 请求参数里的 `session_id` , 然后执行:
```shell
sh ./local_test.sh
```

> **注意** 这个简单的测试脚本只包含一条 `curl` 语句，实际是访问了 Quick Server 的 `_server/helloword/sayhello` 接口。

应该就可以看到 JSON 形式的返回结果：
```JSON
{"hello_world":"earth"}
```

### 用 WebSocket 的方式调用 Quick Server 接口

与使用 HTTP 方式访问一样，需要先得到一个 `session_id` ，参见上面的说明。

> **注意** 更详细的获取 `session_id` 的接口，请参考：[[Quick Server 获取 session_id]]

接下来一样进入 `test` 目录下的 `helloworld/` 目录：
```shell
cd helloworld
```

WebSocket的方式，采用 JSON 作为数据交换协议。采用 js 写的一个简单程序作为客户端。打开文件 `local_test.html` ，可以看到JSON 格式的数据结构如下： 
```JSON
{
        "action": "HelloWorld.sayhello", 
        "name" : "earth",
        "session_id": "3b2eb52af36f6d06b2f6aeb5e416875c"
}
```

> **注意** 与 HTTP 利用 `uri` 进行接口的路由与定位不同，在这里，Quick Server 是利用了 WebSocket 的 JSON 格式的数据包中的一个字段 `action` 来进行接口的路由与定位的。

> **注意** WebSocket的封包格式当然也可以是除了 JSON 之外的其他格式，现在 Quick Server 只支持 JSON 。

然后可以使用一个浏览器打开 `local_test.html` 文件，点击 SayHello 按钮。一样可以看到 Quick Server 返回的结果：
```JSON
{"hello_world":"earth"}
```
