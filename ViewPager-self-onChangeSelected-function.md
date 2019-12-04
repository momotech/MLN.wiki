title: ViewPager:onChangeSelected(function callback)
comments: false
---

# 简介
滑动后选中具体页面位置回调

- @param callback function 回调格式：
 ``` 
 function(number position) 
 	 ---position:结束滚动的page页在ViewPager的位置 
 end ```
⚠️  如果还是在当前Page页面，则不会回调，只有页面position发生变化后才会回调
- @version  sdk1.5.0
