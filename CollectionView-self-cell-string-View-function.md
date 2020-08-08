# 简介
绑定cell

- @param cellID string cellID
- @param cell View cell
- @param callback function 回调格式：
 ``` 
 function(table item,number section,number row) 
 	 ---section：组数 
 	 ---row：行数  
 	 ---返回复用ID，string 
 end
```
