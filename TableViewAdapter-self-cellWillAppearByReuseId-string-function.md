# 简介
cell将要展示时的回调

- @param reuseId string reuseId：复用ID
- @param callback function 回调格式：
 ``` 
 function(table cell,number section,number row) 
 	 ---cell：cell视图表, 类型为Lua中的table，表中仅存在一个元素contentView 
 	 ---section：组数 
 	 ---row：行数 
 end
```

⚠️  需配合reuseId方法使用，iOS端会在刚刚展示的时候就调用，Android会在完全展示后调用
