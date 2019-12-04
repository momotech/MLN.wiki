title: window:backKeyPressed(function a)
comments: false
---

# 简介
设置返回键监听方法

安卓中 Activity 或ViewGroup 中可用，Fragment中还不行
- @param a function 回调格式：
 ``` 
 function() 
 end ```
- @note  需要在显示LuaView视图 生命周期中添加instance.dispatchKeyEvent( event ) iOS是空方法实现

# 示例程序
[window-backKeyPressed-functionDemo](window-backKeyPressed-functionDemo.lua.html)
<div style="width: 200px; margin: auto">![window-backKeyPressed-functionDemo](/pictures/window-backKeyPressed-functionDemo.png)</div>

