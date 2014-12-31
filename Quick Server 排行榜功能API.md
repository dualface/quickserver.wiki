#Quick Server排行榜功能API

##介绍

quick-x-server的排行榜服务，是一个基于websocket的服务， 数据交换格式采用标准json。

##基本JSON结构

基本的json结构为： 

``` json
{
    "action": "RankList.xxx", 
    "param1": "value1", 
    "param2": "value2", 
    ...
    "paramN": "valueN"
}
```

比如将一个玩家的分数插入全服排行榜

那么该http请求的body部分为： 

```json
{
    "action":"RankList.Add", 
    "key": "PlayerName", 
    "value": "99.5"
}
```

##排行榜API

**所有的api都有"ranklist"这个参数来指明需要对哪个ranklist作操作，下面没有列出**。
**所有需要session_id的操作，调用/_server/user/login获取session_id。 session_id中包含了用户名信息。**

###RankList.Count 
* 获取排行榜的大小（排行榜的玩家总数）
* Request json 
```json
{
    "action":"RankList.Count"
    
}
```
  
* Response json
```json
{
    "success": 1, 
    "count": xxxx  // 排行榜的大小
}
```
  
###RankList.Add
* 添加玩家分数进入排行榜
* Resquest json 
```json
{
    "action":"RankList.Add", 
    "session_id": "xxxx",
    "value": "xxxx"   
}
```

* Response json 
```json
{
    "ok": 1
}
```

###RankList.Remove
* 删除一个玩家的数据
* Request json
```json
{
    "action":"RankList.Remove", 
    "session_id": "xxxx"
}
```
* Response json 
```json
{
    "ok": 1
}
```
###RankList.Score
* 获取一个玩家的分数
* Request json
```json
{
    "action":"RankList.Score", 
    "session_id": "xxxx"
}
```
* Response json 
```json
{
    "score": xxxx // 玩家分数
}
```
###RankList.GetScoreRange
* 获取一个分段内的所有玩家数据
* Request json
```json
{
    "action":"RankList.GetScoreRange", 
    "min": "xxxx",   // 区间的左端点
    "max": "xxxx"    // 区间的右端点
}
```
* Response json 
```json
{
    "list" : {                          // 返回的这一区间内的数据
        "Palyer Id" : "Player Score",   // 玩家ID以及玩家分数
        ...
    }
}
```

###RankList.GetRank
* 获取一个玩家的排名
* Request json
```json
{
    "action":"RankList.GetRank", 
    "session_id": "xxxx"
}
```
* Response json 
```json
{
    "rank": xxxx  // 玩家排名
}
```

###RankList.GetRevRank
* 获取一个玩家的倒序排名
* Request json
```json
{
    "action":"RankList.GetRevRank", 
    "session_id": "xxxx"
}
```
* Response json 
```json
{
    "rev_rank": xxxx  // 玩家倒序排名
}
```
###RankList.GetRankRange
* 获取一个排名区间内的所有玩家数据
* Request json
```json
{
    "action":"RankList.GetRankRange", 
    "offset": "xxxx",   // 排名区间开始的位置
    "count": "xxxx"    // 需要获取的排名数量 
}
```
* Response json 
```json
{
    "list": {                       // 返回这一排名区间的数据
        "playerId": "player score"  // 玩家id 以及 玩家的分数
    }
}
```
###RankList.GetRevRankRange
* 获取一个倒序排名区间内的所有玩家的数据， 比如倒数前三名。
* Request json
```json
{
    "action":"RankList.GetRevRankRange", 
    "offset": "xxxx",   // 排名区间开始的位置
    "count": "xxxx"    // 需要获取的排名数量 
}
```
* Response json 
```json
{
    "list": {                       // 返回这一排名区间的数据
        "playerId": "player score"  // 玩家id 以及 玩家的分数
    }
}
```

###RankList.Limit
* 从排行榜末端删除数据，直到满足所限制的大小。
* Request json
```json
{
    "action":"RankList.Limit", 
    "count": "xxxx"   // 限制排行榜的大小
}
```
* Response json 
```json
{
    "ok": 1
}
```

###RankList.RevLimit
* 从排行榜头部删除数据，直到满足所限制的大小。与Limit删除数据的方向相反。
* Request json
```json
{
    "action":"RankList.RevLimit", 
    "count": "xxxx"   // 限制排行榜的大小
}
```
* Response json 
```json
{
    "ok": 1
}
```
