title: window:keyboardShowing(function a)
comments: false
---

# 简介
设置监听键盘的展示和隐藏

该方法监听键盘的状态，展示或隐藏通过返回值标记，并且提供键盘高度以供业务方处理。
- @param a function 回调格式：
 ``` 
 function(boolean isShowing，number keyboardHeight) 
 	 ---isShowing:展示or隐藏 
 	 ---keyBoardHeight:键盘高度，隐藏时为0 
 end ```
