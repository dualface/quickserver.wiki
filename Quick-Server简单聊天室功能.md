#Quick Server简单聊天室功能

Quick Server简单聊天室功能是基于redis进行消息记录同步而实现的一个即时聊天功能。只有一个接口，该接口既用于发送聊天消息，同时也用于拉取聊天室里的聊天记录。所以要用这个接口实现一个简单聊天室，客户端不仅仅在发送时需要调用，还应该用该接口作为一个心跳维持，这样以保持聊天记录的更新。

**该文档的所有接口，都需要session_id校验，参考 **

##聊天室API

目前只有一个API，该API当采用http协议访问的时候，需要使用 **/_server/Chat/broadcast**。不区分大小写。

当采用WebSocket访问该接口时，json数据中必须有action域，值为action名字。访问Chat.broadcast接口， 应该有：“action”：“Friendship.Updateplayer" 。 不区分大小写。

###API错误返回

所有的API错误返回是统一的，返回一个存放error对象的table，包括这两个属性：

```JSON
{
    "err_msg": "error msgs",
    "err_code": "code_of_this_error"
}
```
###Chat.BroadCast

更新一个玩家的分数。该接口有可能会调用微博api更新好友信息。

- user ：用户聊天时的用户名，即昵称。
- content ： 用户发送的聊天内容。

Json示例： 

```JSON
{
    "user": "xiao_ming",
    "content": "hello", 
    "action": "chat.broadCast", 
}
```

Http uri 示例：

```
user=xiao_ming&content=hello
```

返回值示例

```json
{"contents":["xiao_hong:hi","xiao_ming:hello"]}
```

可以看到返回值，不仅会返回当前发送的消息，也会把之前的消息记录返回回来。所以正如前面所说的，客户端在使用这个接口的时候，不仅仅是要在发送消息的时候使用，而且还需要把该接口当作"heartbeat"使用，以保持消息的刷新。