title: ViewPager:cellWillAppear(function callback)
comments: false
---

# 简介
设置cell将要显示回调

设置cell将要显示的回调，业务可以在cell即将显示的时候做一些处理
- @param callback function 回调格式：
 ``` 
 function(table cell,number position) 
 	 ---cell：将要展示的cell 
 	 ---position：将要展示的索引 
 end ```
