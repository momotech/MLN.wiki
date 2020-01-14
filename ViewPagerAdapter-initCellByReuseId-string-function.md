title: ViewPagerAdapter:initCellByReuseId(string a, function b)
comments: false
---

# 简介
初始化一个cell，根据复用ID

根据复用ID初始化对应的cell，该方法建议只做初始化控件操作
- @param a string reuseID：复用ID
- @param b function 回调格式：
 ``` 
 function(table cell,number position) 
 	 ---cell：视图cell，包含了contentView的一个表 
 	 ---position:cell所在页数 
 end ```
- @note  需要配合reuseId方法和fillCellByReuseId方法使用
