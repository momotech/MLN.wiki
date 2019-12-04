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
 	 ---cell：cell视图表 
 end ```
- @note  使用该方法，配合fillCellDataByReuseId和reuseId方法
