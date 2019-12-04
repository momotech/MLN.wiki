title: ViewPager:setTabScrollingListener(function callback)
comments: false
---

# 简介
设置滚动百分比回调

- @param callback function 回调格式：
 ``` 
 function(number progress, number fromIndex, number toIndex) 
 	 ---progress：滚动的百分比 
 	 ---fromIndex：滚动前page的索引 
 	 ---toIndex：滚动后page的索引 
 end ```
- @version  sdk1.5.0
