# Quick-Server获取session_id

在访问Quick-Server的功能之前需要获取session_id。
当使用http协议访问的时候，调用/_server/user/login 接口。也可以使用WebSocket协议访问，这时候，需要在json的action里填写"user.login"。

该接口只需要传递一个参数，就是一个user名字。 

```json
{"user" : "xxxx"}
```

使用uri的格式：

```
user=xxxx
```

成功返回如下：
```json
{"user":"xxxx","session_id":"690e1677184c3247d1234312230b1830"}
```
