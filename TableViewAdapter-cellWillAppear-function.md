title: TableViewAdapter:cellWillAppear(function a)
comments: false
---

# 简介
cell将要展示的回调

- @param a function 回调格式：
 ``` 
 function(table cell,number section,number row) 
 	 ---cell：cell视图表 
 	 ---section：组数 
 	 ---row：行数 
 end ```
- @note  iOS端会在刚刚展示的时候就调用，Android会在完全展示后调用
