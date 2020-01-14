title: ViewPagerAdapter:fillCellData(function a)
comments: false
---

# 简介
填充cell数据的回调

设置填充cell数据的回调，回调中会提供cell和position，以供业务进行区别处理
- @param a function 回调格式：
 ``` 
 function(table cell,number position) 
 	 ---cell:视图cell 
 	 ---position：cell位置 
 end ``` 
- @note  cell是table类型，里边存储了contentView，所以的控件都放到该View上
