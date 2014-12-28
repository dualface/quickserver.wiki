# 用Docker部署Quick-Server

##安装Docker

在ubuntu上安装docker，可以参考 https://docs.docker.com/installation/ubuntulinux/

windows请参考 https://docs.docker.com/installation/windows/

MacOS 请参考 https://docs.docker.com/installation/mac/

> **注意** 强烈建议您在Linux环境配置Docker环境。对于Windows以及Mac OS操作系统，Docker是利用虚拟机(vm)进行支持的。

##拉取Quick-Server镜像

```shell
docker pull chukong/quick-server
```

拉取完成之后，通过命令 
```shell
docker images
```
可以获得拉取的镜像ID，是一串无规律的字符串，比如 e5d1037c5e99

##建立容器运行镜像

需要注意的是在运行这个docker镜像的时候，应该把docker容器的端口与云服务器端口映射绑定。使用docker run 的 *-p* 参数。

假如我的服务器的外网ip是115.28.86.110， 那么在启动这个镜像容器的时候应这样：
```shell
docker run -p 115.28.86.110:9000:9000 -t -i e5d1037 /bin/bash
```
这样就把容器内的端口9000与云主机的端口9000绑定起来，当有外部请求访问9000端口的时候，容器内运行的服务会在9000端口收到请求。
上面命令的参数*-t* 和 *-i* 会使你运行shell进入到容器内部交互。
> **注意** 更多细节可以使用 *docker run --help* 命令查看。

##在容器内运行Quick-Server

执行以下命令：

```shell
cd /opt
./start_quick_server.sh
```

如果要停止运行Quick-Server，在/opt目录下执行 
```shell
./stop_quick_server.sh
```

## 通过HTTP访问Quick-Server自带的服务

再访问任何一个服务之前，需要获取一个session_id。

> **注意** 更详细的获取session_id的接口，请参考：[Quick-Server获取session_id](https://github.com/dualface/quickserver/wiki/Quick-Server%E8%8E%B7%E5%8F%96session_id)

利用curl， 命令如下：
```
curl -H 'Content-Type: application/json' -d '{"id":"a_name"}' http://your_host_address:8088/_Server/user/session
```

然后利用得到的session_id访问hello服务，curl命令如下：

```
curl -H 'Content-Type: application/json' -d '{"name":"a_name", "session_id" :"xxxx"}' http://your_host_address:8088/_Server/Say/Sayhello
```

会看到服务器返回结果: 

```JSON
{"hi_in_server":"a_name"}
```

> **注意** 上面用curl访问的http链接中的 **_Server**， 当你使用HTTP协议访问Quick-Server自带的服务，比如排行榜和对象存储，**_Server** 是在uri中是必须的保留字, 不分大小写。具体格式为：

```
http://host-address:port/_Server/AcationModulueName/ActionName
```
## 通过WebSocket访问Quick-Server的服务

对于WebSocket，访问可以参考下面的 javascript代码片段，写一个小例子：
```javascript
ws = new WebSocket('ws://your_host_address:8088/test')

var data = {
         "_msgid": msg_id, 
         "session_id": "xxxx",
         "action": "say.sayhelLO", 
         "name": "a_name"                                                                                           
    }
var jsonData = JSON.stringify(data);
ws.send(jsonData);

ws.close();

```
其中*_msgid*可以是一个任意整数，主要用于客户标识socket通信中的来回消息。Quick-Server在返回对应的请求的时候，会添加同样的*_msgid*。

一样会看到服务器返回结果: 
```JSON
{"hi_in_server":"a_name"}
```
