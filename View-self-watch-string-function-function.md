# 简介
观察数据修改，并回调；监听最后一个key的值变化(eg:若监听Model.data.key，则只有key值变化时才会回调)

当属性发生改变的时候，function会被调用.
@overload fun(key:void, func:fun(new):void)
- @param var string Model属性
- @param filterFunc function
- @param callback function 回调格式：
 ``` 
 function(string new) 
 end 
 ```
