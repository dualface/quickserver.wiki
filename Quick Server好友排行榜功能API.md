#Quick Server好友排行榜功能API

好友排行榜功能是Quick-Server提供的一个基于社交平台（目前只支持微博）好友关系的游戏排行榜。采用json作为数据交换格式。

##好友排行榜API

下列所有API当采用http协议访问的时候，需要使用/_server/module_name/action_name的uri。比如，访问Friendship.Updateplayer接口需要使用 **/_server/friendship/updateplayer**。不区分大小写。

当采用WebSocket访问下列接口时，json数据中必须有action域，值为action名字。比如，访问Friendship.Updateplayer接口， 应该有：“action”：“Friendship.Updateplayer" 。 不区分大小写。

###Friendship.Updateplayer

###Friendship.Friends

###Frinedship.Ranklist