title: window:backKeyPressed(function a)
comments: false
---

<div style="width: 160px; float:right;  margin: auto">![window-self-backKeyPressed-functionDemo](/pictures/window-self-backKeyPressed-functionDemo.png)</div>

# 示例程序
 可使用[扫码工具](../docs/scanApp.html)，扫描右侧二维码，快速查看Demo效果
 [点击查看window-self-backKeyPressed-function的Demo](window-self-backKeyPressed-functionDemo.lua.html)

# 简介
设置返回键监听方法

安卓中 Activity 或ViewGroup 中可用，Fragment中还不行
- @param a function 回调格式：
 ``` 
 function() 
 end ```
⚠️  仅Android有效，IOS空实现 
 安卓原生端需要做如下处理：
  1) Activity或ViewGroup中此方法可生效，Fragment中暂时还不会生效; 
  2) 在显示LuaView的Activity中 dispatchKeyEvent() 方法添加如下代码：
  ``` 
  if (event.getKeyCode() == KeyEvent.KEYCODE_BACK && event.getAction() != KeyEvent.ACTION_UP) { MLSInstance.dispatchKeyEvent(event);}
 ```
