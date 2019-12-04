title: WaterfallAdapter:heightForCell(function a)
comments: false
---

# 简介
回调cell高度

根据组数和行数，回调每个Item的高度
- @param a function 回调格式：
 ``` 
 function(number section, number row) 
 	 ---section: 分组数 
 	 ---row:行数 
 end ```
- @note  用的时候记得这些参数索引都是从1开始
