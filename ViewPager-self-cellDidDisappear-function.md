title: ViewPager:cellDidDisappear(function callback)
comments: false
---

# 简介
设置cell已经消失的回调

设置cell已经消失的回调，业务可以在cell已经消失后做一些处理
- @param callback function 回调格式：
 ``` 
 function(table cell, number position) 
 	 ---cell：将要消失的cell  
 	 ---position：将要消失的索引 
 end ```
