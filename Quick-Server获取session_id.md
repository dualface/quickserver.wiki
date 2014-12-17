# Quick-Server获取session_id

在访问Quick-Server的功能之前需要获取session_id。
当使用http协议访问的时候，调用/_server/user/session接口。也可以使用WebSocket协议访问，这时候，需要在json的action里填写"user.session"。

该接口只需要传递一个参数，就是一个id，可以是任意字符串，在实际应用中，往往可以是一个与客户端相关的id, 应该具有唯一性。 比如客户端设备uid，或者客户端程序用户名。 

```json
{"id" : "xxxx"}
```

使用uri的格式：

```
id=xxxx
```

成功返回如下：
```json
{"session_id":"690e1677184c3247d1234312230b1830"}
```
