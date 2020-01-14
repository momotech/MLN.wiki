title: TableViewAdapter:cellDidDisappearByReuseId(string a, function b)
comments: false
---

# 简介
cell已经消失后的回调

- @param a string reuseId：复用ID
- @param b function 回调格式：
 ``` 
 function(table cell,number section,number row) 
 	 ---cell：cell视图表 
 	 ---section：组数 
 	 ---row：行数 
 end ```
- @note  需配合reuseId方法使用
