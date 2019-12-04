title: TableViewAdapter:initCell(function a)
comments: false
---

# 简介
设置初始化cell的回调

- @param a function 回调格式：
 ``` 
 function(table cell) 
 	 ---cell：cell视图表, 类型为Lua中的table，表中仅存在一个元素contentView 
 end ```
⚠️  注意：方法中获取cell中控件宽/高是不准确的
