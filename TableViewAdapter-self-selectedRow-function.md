title: TableViewAdapter:selectedRow(function a)
comments: false
---

# 简介
设置点击cell的回调

- @param a function 回调格式：
 ``` 
 function(table cell,number section,number row) 
 	 ---cell：cell视图表, 类型为Lua中的table，表中仅存在一个元素contentView 
 	 ---section：组数 
 	 ---row：行数 
 end ```
