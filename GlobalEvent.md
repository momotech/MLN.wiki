[点击查看GlobalEvent的Demo](https://github.com/momotech/MLN/wiki/GlobalEventDemo.lua)
# 继承关系 
> [GlobalEvent](https://github.com/momotech/MLN/wiki/GlobalEvent) 

# 简介
用于lua与源生数据通信，一对多形式，在源生向lua发送消息的时候，也要记得使用event_msg键值将要发送的数据进行包装

通知（广播）
# API
#### ~~addEventListener(string a, function b)~~ [❌](https://github.com/momotech/MLN/wiki/GlobalEvent-self-addEventListener-string-function)
 在lua中添加一个事件监听回调
<br>⚠️  该方法已弃用，用addListener代替

#### [removeEventListener](https://github.com/momotech/MLN/wiki/GlobalEvent-self-removeEventListener-string)(string a)
 在lua中移除对某个事件的监听

#### [postEvent](https://github.com/momotech/MLN/wiki/GlobalEvent-self-postEvent-string-Map)(string a, [Map](https://github.com/momotech/MLN/wiki/Map) b)
 在lua中发送事件通知

#### [addListener](https://github.com/momotech/MLN/wiki/GlobalEvent-self-addListener-string-function)(string a, function b)
 在lua中添加对某个事件的监听
<br>⚠️  建议使用该方法，两端数据结构一致

