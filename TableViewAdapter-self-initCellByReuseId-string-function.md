title: TableViewAdapter:initCellByReuseId(string a, function b)
comments: false
---

# 简介
设置初始化cell的回调

根据复用ID，组数和行数进行初始化cell的回调
- @param a string reuseID：复用ID
- @param b function 回调格式：
 ``` 
 function(table cell) 
 	 ---cell：cell视图表, 类型为Lua中的table，表中仅存在一个元素contentView 
 end ```
⚠️  使用该方法，配合fillCellDataByReuseId和reuseId方法，注意：方法中获取cell中控件宽/高是不准确的
