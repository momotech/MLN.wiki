title: ViewPagerAdapter:initCell(function a)
comments: false
---

# 简介
初始化cell的回调

默认的初始化cell的回调方法
- @param a function 回调格式：
 ``` 
 function(table cell,number position) 
 	 ---cell:视图cell 
 	 ---position:cell的位置 
 end ```
⚠️  不要在这个方法里面获取cell的宽高属性
