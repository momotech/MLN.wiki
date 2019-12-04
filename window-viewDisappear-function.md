title: window:viewDisappear(function a)
comments: false
---

# 简介
设置页面隐藏时回调

该方法会在页面退出时调用，当该页面为APP展示页面时，APP切前后台也会触发。
- @param a function 回调格式：
 ``` 
 function() 
 end ```
- @note  建议写在lua代码的最后，这样所有的调用方法都已加载

# 示例程序
[window-viewDisappear-functionDemo](window-viewDisappear-functionDemo.lua.html)
<div style="width: 200px; margin: auto">![window-viewDisappear-functionDemo](/pictures/window-viewDisappear-functionDemo.png)</div>

