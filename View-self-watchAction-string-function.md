# 简介
观察对象,只有在var被直接赋值才会触发回调

当属性发生改变的时候，function会被调用.
- @param var string 被观察对象
- @param callback function 回调格式：
 ``` 
 function(string new) 
 end 
 ```
