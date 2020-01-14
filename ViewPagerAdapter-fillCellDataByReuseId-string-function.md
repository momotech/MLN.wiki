title: ViewPagerAdapter:fillCellDataByReuseId(string a, function b)
comments: false
---

# 简介
填充cell数据，根据复用ID

填充cell的数据，根据复用ID，该方法里做数据赋值操作
- @param a string 复用ID
- @param b function 回调格式：
 ``` 
 function(table cell,number position) 
 	 ---cell:视图cell 
 	 ---position:cell的位置 
 end ```
