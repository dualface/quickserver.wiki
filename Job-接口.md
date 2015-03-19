## Job 接口设计

目标：

- 为开发者提供后台任务机制

Job 的属性：

-   data：job 包含的数据，通常是一个 JSON 字符串
-   priority 优先级：越小优先级越高。提供三个预定义的级别，默认为 NORMAL：
    -   HIGH = 0
    -   NORMAL = 5000
    -   LOW = 10000
-   delay 延迟（秒）：默认值 0
-   ttr 运行时间限制（秒）：用于限制 worker 执行这个 job 时的时间限制，最小值为 1，默认值 30


### add(data, [priority], [delay], [ttr])

add() 添加一个任务到队列中，并返回 jobId。失败返回 false 和错误信息。

### query(jobId）

query() 查询指定 jobId 的任务，并返回任务属性。失败返回 false 和错误信息。

### remove(jobId)

remove() 删除指定 jobId 的任务，成功返回 true，失败返回 false 和错误信息。

参考：

-   [beanstalkd protocol v1.3](https://github.com/kr/beanstalkd/blob/v1.3/doc/protocol.txt)
