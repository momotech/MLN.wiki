title: TableViewAdapter:fillCellDataByReuseId(string a, function b)
comments: false
---

# 简介
设置进行数据赋值的回调

根据复用ID，组数和行数进行cell的数据赋值操作
- @param a string reuseId：复用ID
- @param b function 回调格式：
 ``` 
 function(table cell,number section,number row) 
 	 ---cell：cell视图表 
 	 ---section：组数 
 	 ---row：行数 
 end ```
- @note  使用该方法，配合reuseId和initCellByReuseId方法
