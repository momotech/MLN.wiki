title: TableViewAdapter:selectedRowByReuseId(string a, function b)
comments: false
---

# 简介
点击了某行

- @param a string reuseId：复用ID
- @param b function 回调格式：
 ``` 
 function(table cell,number section,number row) 
 	 ---cell：cell视图表, 类型为Lua中的table，表中仅存在一个元素contentView 
 	 ---section：组数 
 	 ---row：行数 
 end ```
