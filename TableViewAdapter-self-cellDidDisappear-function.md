title: TableViewAdapter:cellDidDisappear(function a)
comments: false
---

# 简介
cell已经消失后的回调

- @param a function 回调格式：
 ``` 
 function(table cell,number section,number row) 
 	 ---cell：cell视图表, 类型为Lua中的table，表中仅存在一个元素contentView 
 	 ---section：组数 
 	 ---row：行数 
 end ```
⚠️  注意时机问题，即该回调的调用时机是cell已经消失
