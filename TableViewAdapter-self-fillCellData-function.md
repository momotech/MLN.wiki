title: TableViewAdapter:fillCellData(function a)
comments: false
---

# 简介
设置cell赋值的回调

根据cell，组数和行数对cell进行赋值操作
- @param a function 回调格式：
 ``` 
 function(table cell,number section,number row) 
 	 ---cell：cell视图表, 类型为Lua中的table，表中仅存在一个元素contentView 
 	 ---section：组数 
 	 ---row：行数 
 end ```
⚠️  注意：方法中获取cell中控件宽/高是不准确的
