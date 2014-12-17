#从一些例子开始访问Quick-Server

## 利用Docker快速部署 Quick-Server

1. 安装Docker。 
2. 拉取Quick-Server的镜像。

    ```shell
    docker pull chukong/quick-server
    ```

3. 建立一个容器，并运行这个镜像。将它的8088端口映射到主机的8088端口。参数*-p*是将一个运行容器的端口与主机端口绑定。参数*-i*是以交互方式运行容器，参数*-t*一般与*-i*一起使用，以终端方式登录容器。更多关于Docker的介绍和使用请参考 [Docker文档](http://docker-doc.readthedocs.org/zh_CN/latest/index.html) 。

    ```shell
    docker run -p your_host_address:8088:8088 -t -i e5d1037 /bin/bash
    ```

4. 在容器里切换到/opt目录，运行脚本**start_quick_server.sh**。

    ```shell
    cd /opt
    ./start_quick_server.sh
    ```

5. 此时服务器部署完成，并且已经在你的主机的端口8088监听了。

> **注意** 更多详细的信息，可以参考[用Docker部署Quick-Server](https://github.com/dualface/quickserver/wiki/%E7%94%A8Docker%E9%83%A8%E7%BD%B2Quick-Server) 


## 利用HTTP和WebSocket访问Quick-Server的服务

### 通过HTTP访问Quick-Server自带的服务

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
### 通过WebSocket访问Quick-Server的服务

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
