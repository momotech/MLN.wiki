title: WaterfallAdapter:headerValid(function a)
comments: false
---

# 简介
回调header是否有效

回调首个header高度，WaterfallView只能有一个header
- @param a function 回调格式：
 ``` 
 function(number section) 
 	 ---section: 分组数 
  	 return true or false 
 end ```
