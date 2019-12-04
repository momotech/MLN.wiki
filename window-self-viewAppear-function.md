title: window:viewAppear(function a)
comments: false
---

<div style="width: 160px; float:right;  margin: auto">![window-self-viewAppear-functionDemo](/pictures/window-self-viewAppear-functionDemo.png)</div>

# 示例程序
 可使用[扫码工具](../docs/scanApp.html)，扫描右侧二维码，快速查看Demo效果
 [点击查看window-self-viewAppear-function的Demo](window-self-viewAppear-functionDemo.lua.html)

# 简介
设置页面显示时回调

该方法会在页面进入时调用，当该页面为APP展示页面时，APP切前后台也会触发。
- @param a function 回调格式：
 ``` 
 function() 
 end ```
⚠️  建议写在lua代码的最后，这样所有的调用方法都已加载
