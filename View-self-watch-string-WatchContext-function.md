# 简介
观察数据修改，并回调；监听最后一个key的值变化(eg:若监听Model.data.key，则只有key值变化时才会回调)

当属性发生改变的时候，function会被调用.
- @param var string Model属性
- @param context WatchContext 选择监听数据的修改端，可选只监听Lua端修改（LUA）、只监听原生修改（NATIVE）、或都监听（ALL）
- @param callback function 回调格式：
 ``` 
 function(string new) 
 end 
 ```
