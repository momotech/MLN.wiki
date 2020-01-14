title: ViewPagerAdapter:getCount(function a)
comments: false
---

# 简介
回调ViewPager的总页数

设置页数的回调，在ViewPager需要的时候进行获取
- @param a function 回调格式：
 ``` 
 function() 
 ---返回值：总页数 
 end ``` 
- @note  viewPager只有一组，所以不会回调section
