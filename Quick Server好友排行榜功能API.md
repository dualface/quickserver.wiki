#Quick Server好友排行榜功能API

好友排行榜功能是Quick-Server提供的一个基于社交平台（目前只支持微博）好友关系的游戏排行榜。在WebSocket协议下，采用json作为数据交换格式。在Http协议下采用标准Http uri或者json传递数据。

##好友排行榜API

下列所有API当采用http协议访问的时候，需要使用/_server/module_name/action_name的uri。比如，访问Friendship.Updateplayer接口需要使用 **/_server/friendship/updateplayer**。不区分大小写。

当采用WebSocket访问下列接口时，json数据中必须有action域，值为action名字。比如，访问Friendship.Updateplayer接口， 应该有：“action”：“Friendship.Updateplayer" 。 不区分大小写。

###API错误返回

所有的API错误返回是统一的，返回一个存放error对象的table，包括这两个属性：

```JSON
{
    "err_msg": "error msgs",
    "err_code": "code_of_this_error"
}
```
###Friendship.Updateplayer

更新一个玩家的分数。该接口有可能会调用微博api更新好友信息。

- app ：用户游戏产品ID，任意字符串。**但是，请保证对于同一款游戏产品使用一样的名字，以保证排行榜的正确性。**
- source ：指定用户的来源社交平台，可以是任意字符串，**但是，请保证对于同一平台，使用同样的字符串。**
- access_token : 第三方社交网站的授权access_token，比如微博的授权access_token。
- id ： 第三方社交网站的用户id，比如微博的用户id， 这里要针对不同的社交平台的开放api来区分到底是数字uid还是用户名字符串。
- score: 该玩家的分数，或者在"playlevel"参数存在时，为某一关卡的分数。
- playlevel: 可选参数。指定关卡数。

Json示例： 

```JSON
{
    "app": "mygame", 
    "source": "sina_weibo",
    "access_token": "xxxxxxx", 
    "id": "1234567890",  -- 根据微博的api文档，里面的微博用户id是用一个10位的整数。
    "score": "1000", 
    "playlevel": "10"
}
```

Http uri 示例：

```
app=mygame&source=sina_weibo&access_token=xxxxx&id=1234567890&score=1000&playlevel=10
```

返回值示例

```json
{"ok": 1}
```

###Friendship.Friends

返回用户的社交平台的好友列表。该接口有可能会调用微博api获取新的好友信息。

- app ：用户游戏产品ID，任意字符串。**但是，请保证对于同一款游戏产品使用一样的名字，以保证排行榜的正确性。**
- source ：指定用户的来源社交平台，可以是任意字符串，**但是，请保证对于同一平台，使用同样的字符串。**
- access_token : 第三方社交网站的授权access_token，比如微博的授权access_token。
- id ： 第三方社交网站的用户id，比如微博的用户id， 这里要针对不同的社交平台的开放api来区分到底是数字uid还是用户名字符串。

Json示例

```JSON
{
    "app": "mygame", 
    "source": "sina_weibo",
    "access_token": "xxxxxxx", 
    "id": "1234567890",  -- 根据微博的api文档，里面的微博用户id是用一个10位的整数。
}
```

Http uri 示例：

```
app=mygame&source=sina_weibo&access_token=xxxxx&id=1234567890
```

返回值示例

```json
{"friends": ["friend1", "friend2", ...]}
```

###Frinedship.Ranklist

返回用户的好友排行榜，该接口有可能会调用微博api获取新的好友信息。

- app ：用户游戏产品ID，任意字符串。**但是，请保证对于同一款游戏产品使用一样的名字，以保证排行榜的正确性。**
- source ：指定用户的来源社交平台，可以是任意字符串，**但是，请保证对于同一平台，使用同样的字符串。**
- access_token : 第三方社交网站的授权access_token，比如微博的授权access_token。
- id ： 第三方社交网站的用户id，比如微博的用户id， 这里要针对不同的社交平台的开放api来区分到底是数字uid还是用户名字符串。
- playlevel: 可选参数。指定关卡数。**指定该参数，那么接口将返回在指定关卡下的好友排行榜。**

Json示例

```JSON
{
    "app": "mygame", 
    "source": "sina_weibo",
    "access_token": "xxxxxxx", 
    "id": "1234567890",  -- 根据微博的api文档，里面的微博用户id是用一个10位的整数。
    "playlevel": "8",
}
```

Http uri示例

```
app=my_app&source=weibo&id=0000000001&access_token=abcd&playlevel=10
```

返回值示例

排行榜是按照从大到小进行排序的。

```Json
{"res": [{"id": "friend1", "score":"1000"}, {"id": "friend2", "score":"990"},...]}
```

###Friendship.Score

返回指定id的游戏玩家的分数，一般用于返回某个好友的分数。

- app ：用户游戏产品ID，任意字符串。**但是，请保证对于同一款游戏产品使用一样的名字，以保证排行榜的正确性。**
- source ：指定用户的来源社交平台，可以是任意字符串，**但是，请保证对于同一平台，使用同样的字符串。**
- id ： 第三方社交网站的用户id，比如微博的用户id， 这里要针对不同的社交平台的开放api来区分到底是数字uid还是用户名字符串。
- playlevel: 可选参数。指定关卡数。如果指定了关卡数，那么只会返回该关卡的分数。

Json示例

```JSON
{
    "app": "mygame", 
    "source": "sina_weibo",
    "id": "1234567890",  -- 根据微博的api文档，里面的微博用户id是用一个10位的整数。
    "playlevel": "8",
}
```

Http uri示例

```
app=my_app&source=weibo&id=0000000001&access_token=abcd&playlevel=10
```

返回值示例

当没有指定playlevel参数时候，返回该玩家的所有分数。"scores"的值是一个json子对象，域名是关卡编号，值代表该关卡的分数。

```Json
{"scores": {"1": "1000", "2": "800",...}}
```

当指定了playlevel参数，只会返回某一关卡的分数。

```Json
{"score": "1000"}
```