# 对接接口
CQLESS使用反向Websocket对接CQHTTP机器人，并且支持多机器人同时接入，对接API如下
```shell
http://gateway:port/cqless
```

# 配置命令
通过配置文件配置好命令前缀，默认为`!!`，随后CQLESS将会已空格为分界符分离出命令对应的函数名以及请求参数

以`!!helloworld/echo 别当复读机啦！`为例，CQLESS将会检查消息是否为定义好的命令并分离出函数名称`helloworld/echo`和参数`别当复读机啦！`

CQLESS支持二级命令，也就是说命令中只能包含一个`/`分隔符，请求的终端为函数中对应的路由地址，如以下指令则现阶段无法支持
```shell
!!helloworld/echo/nini
!!helloworld/e/dfdf/asdf
```

# 快速回复
CQLESS同样支持和原生CQHTTP一样的快速回复功能，仅支持格式为`text`和`application/json`的数据回复

当函数回复的数据格式为`text`时，CQLESS将会直接将返回的数据通过机器人发出

当函数回复的数据格式为`application/json`时，则CQLESS会检查回复数据中是否存在`reply`字段，例如
```json
{
  "reply": "别当复读机啦！"
}
```

如果不需要快速回复，则务必设置函数返回的状态码为204（与CQHTTP相同）