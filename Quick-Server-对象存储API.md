#Quick Server 对象存储API
##API基本JSON格式

都应该是如下的table, 可以方便的转换为json, 其中index和id是可选域。

```JSON
{
    "action": "ActionName",
    "rawdata": [
        {
            "key_name1": "key_name1",
            
        }
        
        ...
    
        {
            "key_nameN": "key_nameN", 
        }
    ]
    
    "id": "object id"
    "indexes": ["key_name1", "key_name3", ...],
    "additional_info": ["IP", "TIME"]
}
```

> **NOTE**
如果使用"addtional_info"域，那么一些关键字将会让服务器自动在rawdata域里添加额外的信息。当前支持的关键字有"IP"和"TIME"，分别用于得到存储请求的远程IP和请求的时间。
需要注意的是，现在支持关键字的接口，仅有Store.SaveObj 和 Store.UpdateObj

##API错误返回

所有的API错误返回是统一的，返回一个存放error对象的table，包括这两个属性：

```JSON
{
    "error_msg": "error msgs",
    "error_code": "code_of_this_error"
}
```

error_msg存放用于描述这个错误的字符串，error_code是该错误的代码。

##API

###**Store.SaveObj**

将一个对象存入数据库的对应表中， 如果data中设置了index属性，那么该函数会建立这一属性的索引。

####API示例：

```json
{
    "action": "Store.SaveObj", 
    "rawdata": [
        {"key1": "value1"}, 
        {"property": "value2"},
        {"name": "value3"}
    ], 
    "indexes": ["key1", "property"]
 } 

```
> **NOTE**  
Store.SaveObj不需要"id"域，该接口会生成一个字符串id并返回给客户端。该ID实际上是对象的SHA1摘要。
"indexes"指定的属性，都会为其建立索引表

####返回值

* 正常返回该对象的id。
  例如：

  ```JSON
    {"id":"iKFmXEK\/MyN7wAycWv75sjlDpWI"}
  ```
 
* 出错情况下，见[api错误返回](#api错误返回)

###**Store.UpdateObj**

更新对象的内容。该API不能设置"index"域。

####API示例：

```JSON
{
    "action": "Store.UpdateObj", 
    "rawdata": [
        {"key1": "value1"}, 
        {"property": "value2"},
        {"name": "value3"}
    ],
    "id": "iKFmXEK\/MyN7wAycWv75sjlDpWI",
    "indexes": ["key1"]
 }
```
> **NOTE** 
对于对象已经存在的属性，将用新的值取代旧的值；对于对象没有的属性，将给对象添加新的属性。
"indexes"指定的属性，如果原来没有为其建立索引表，则会为其建立索引表。
该API还会根据更新后的属性，更新所有已经存在的索引表。

####返回值

* 正常返回被更新后对象的id
例如： 
```JSON
{"id": "mI8w24ZxyQMHu5DxF4KghBIYia8"}
```
> **NOTE** UpdateObj返回的ID是原对象被更新后，重新计算的SHA1的摘要

* 出错情况下，见[api错误返回](#api错误返回)

###**Store.FindObj**

根据对象的ID查找一个对象。

####API示例：

```JSON
{
    "action": "Store.FindObj",
    "id": "mI8w24ZxyQMHu5DxF4KghBIYia8" 
}
```

也可以使用一个特定的属性值来查找对象，前提是该属性值以及有索引，否则会返回错误。
例如：
```JSON
{
    "action": "Store.FindObj",
    "property": "name", 
    "peroperty_value": "dog"
}
```

> **NOTE**
两种查找方式任选其一， 如果同时存在，将使用对象的ID来进行查找。

####返回值

* 正常情况下返回一个对象
例如：
```JSON
{
"objs":[
            {
                "updated":"2014-07-15 10:41:13",
                "added_id":27,
                "body":"{\"key1\":\"yeah!!!!\",\"property\":\"lovelove\",\"name\":\"dog\"}",
                "id":"mI8w24ZxyQMHu5DxF4KghBIYia8"
            }
       ]
}
```
> **NOTE** 返回的JSON里包括一个objs的array，便于以后扩展。每一个对象都包含了对象的最后更新时间("updated"), 对象的内容("body"), 对象的ID 以及"added_id"(对象在sql数据库中的序号）

* 出错情况下，见[api错误返回](#api错误返回)

###**Store.DeleteObj**

根据对象的ID，删除对象。

####API示例：

```JSON
{
    "action": "Store.DeleteObj",
    "id": "mI8w24ZxyQMHu5DxF4KghBIYia8"
}
```

####返回值

* 正常情况下返回被删除对象的ID
例如：
```JSON
{"id": "mI8w24ZxyQMHu5DxF4KghBIYia8"}
```

* 出错情况下，见[api错误返回](#api错误返回)


###**Store.CreateIndex**

根据提供的属性名，创建属性索引表。

####API示例:

```JSON
{
    "action": "Store.CreateIndex", 
    "property": "property_name"
}
```

####返回值

* 正常情况下返回"OK"域
例如：
```JSON
{"ok"： 1}
```

* 出错情况下， 见[api错误返回](#api错误返回)


###**Store.DeleteIndex**

根据提供的属性名, 删除属性索引表。

####API示例:

```JSON
{
    "action": "Store.DeleteIndex",
    "property"："property_name"
}
```

####返回值

* 正常情况下返回"ok"域
例如：
```JSON
{"ok": 1}
```

* 出错情况下，见[api错误返回](#api错误返回)