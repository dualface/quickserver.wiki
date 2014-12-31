#Quick Server用户部署并运行自定义代码

## 基本流程和原理

该功能的基本流程如下：

1. 用户建立一个git仓库用于保存自定义的lua代码。并且在服务器上有对应的本地仓库。

    > **注意** 服务器上的git仓库目录，请用chmod命令保持other用户有写权限： *chmod o+w -R git_repo_dir*.

1. 用户依照一些简单的限制，编写自定义接口的lua代码。上传到远程git仓库。
1. 用户调用/_server/user/uploadcodes HTTP接口通知服务器, 或者经过websocket接口，action为"user.uploadcodes"。均不区分大小写。
1. 服务器收到请求之后，会根据config.lua（下文介绍）的配置将上传的lua文件部署到正确位置。并返回ok。
1. 此时用户可以根据自己定义的接口通过HTTP或者websocket协议对接口进行调用了。

## 修改Quick-Server config文件

config.lua文件的位置位于/opt/quick-x-server/src/server/

config表中有一项 **userDefinedCodes**， 下面有三个可以配置的子项

- localRepo 配置当前服务器的本地代码库，它应该是一个git本地仓库的路径，对应用户自定义代码提交的远程仓库。
- localDest 配置当前服务器将自定义lua代码部署到的目标目录，一般不要更改。
- uriPrefix 配置当前服务器自定义接口的HTTP uri前缀与用户自定义代码目录的映射。该表，决定了自定义接口的HTTP uri的第一个下划线后的内容。当用WebSocket访问用户自定义接口时，该配置决定了json结构中**user_def_mod**的内容，是哪个用户自定义代码的目录。比如用户自定义服务say.sayhello所在的SayAction.lua放在module1目录下，那么如果进行如下配置：
    ```lua
    uriPrefix  = {
                 module1 = "http_test1"
    },

    ```
则用HTTP访问该接口时，uri为 /http_test1/Say/sayhello, 不区分大小写。
用WebSocket访问该接口时，json中的**user_def_mod**的内容为“module1”。

这里有一个完整配置的例子：

```lua
userDefinedCodes = {
    localRepo = "/home/cheeray/work/user_codes",
    localDest = "/home/cheeray/work/quick-server/src/server/user_codes",
    uriPrefix  = {
        module1 = "http_test1",
        module2 = "http_test2",
    },
},
```

> NOTE 参数 **uriPrefix** 必须是一个**table**。

## 编写自定义的lua代码

这里给出一个例子， 如何编写自定义的lua代码。 

```LUA
-- define action obj, notice its name should be same to file name. 
local SayAction = class("SayAction", cc.server.ActionBase)

-- construct func
function SayAction:ctor()
end

-- define actions, param 'data' is necessary. 
-- it means you can call this interface via uri '/prefix/Say/SayHello' 
function SayAction:SayHelloAction(data)

    -- use json lib 
    local jsonStr = json.encode(data)
    return self:SayFunc(jsonStr)
end

-- another action
function SayAction:SayHiAction(data)

end

-- you can write other func
function SayAction:SayFunc(jsonStr)
    local tbl = json.decode(jsonStr)

    -- return a table
    return {hi = tbl.name}
end

-- you can write more functions and codes, according to your requirement.
function SayAction:Funcs()
end

local function Funcs()
end

return SayAction

```

有几点要注意：

1. 保证类的名字与lua代码文件的名字一致。需要以Action为后缀，比如SayAction.lua
1. 自定义代码的文件名必须第一个字母大写后面小写，然后跟后缀， 比如RanklistAction.lua，而不是RankListAction.lua
1. 需要继承于cc.server.ActionBase类。
1. 可以有构造函数。
1. 成员函数需要一个参数，来获得请求传入的参数。
1. 实现具体action的成员函数的函数名必须以Action为后缀，比如上面的SayAction:SayHello **Action** (data)。
1. action的成员函数名和文件名一样必须第一个字母大写后面小写，然后跟后缀，比如SayAction:SayhelloAction(data)，而不是SayAction:SayHelloAction(data)。
1. 可以使用Quick-Server里的第三方库，比如上面代码例子中的json
1. 可以任意自行添加其他功能函数。

## 调用uploadcodes接口通知服务器

> *注意* 下面的所有接口调用都需要session_id, 为了简便，下面的curl例子都省略了这个参数。获取session_id请参考：
[Quick-Server获取session_id](https://github.com/dualface/quickserver/wiki/Quick-Server%E8%8E%B7%E5%8F%96session_id)

/_server/user/uploadcodes 接口是一个基于HTTP GET方法的接口。必须带一个参数**commit**, 指示要更新至的git 提交id。

一个调用例子如下， 比如自定义的lua文件名是SayAction.lua和HiAction.lua： 
```
curl "http://quick_server_name:8088/_Server/user/uploadcodes?commit=a068face"
```
正常部署之后，服务器会返回"ok"。

同样，也可以使用WebSocket接口也可以部署代码。与其他接口使用WebSocket的方式一样，需要"action"域的内容为"user.uploadcodes"。

## 调用自定义的接口，运行自定义的lua代码

以上面的代码为例。Action类是"SayAction" 其中有一个成员函数为"SayHelloAction", 所以对于websocket来说， action 就是"Say.SayHello"，并且加上一个域**user_def_mod**，内容为配置文件中配置的module名字，比如上面配置例子中的module1。具体的调用例子和ranklist一样，这里就不复述了。

对于HTTP来说，调用的url如下：
```
http://quick_server_name:8088/uriPrefix/Say/SayHello
```
其中**uriPrefix**是在上文所述的 config文件中定义的。

我们的SayAction：SayHelloAction中会取到一个name的值，然后构造成一个table并返回给客户端。
可以使用curl作为测试： 

```
curl http://quick_server_name:8088/uriPrefix/Say/SayHello？name=a_name
```

服务器会返回
```JSON
{"hi": "a_name"}
```

当然你也可以使用POST以及json的方式调用这个接口。我们给curl 加上*-d*参数： 
```
curl -d 'name=a_name' http://localhost:8088/uriPrefix/Say/SayHello
```
一样得到了正确的返回:
```JSON
{"hi": "a_name"}
```

如果用json的形式调用，我们还需要加上一个http请求头限制， 用curl可以这样：
```
curl -H 'Content-Type: application/json' -d '{"name":"a_name"}' http://localhost:8088/uriPrefix/Say/SayHello
```
上面的 *-H* 参数，是设置了 "Content-Type"为json格式，然后POST的消息体里用json来表达name参数。
一样得到了正确的返回：
```JSON
{"hi": "a_name"}
```

> **注意** 您也可以使用Quick-Server源码目录下的/test/user_def_code/test.sh直接进行测试。在测试之前，请使用/test/user_login/test.sh获取session_id并修改。