title: ViewPager:endDragging(function callback)
comments: false
---

# 简介
page页结束滚动时回调

设置page页结束滚动时的回调，会回调结束滚动时的页面位置
- @param callback function 回调格式：
 ``` 
 function(number position) 
 	 ---position:结束滚动的page页在ViewPager的位置 
 end ```
⚠️  索引从1开始
