title: ViewPagerAdapter:reuseId(function a)
comments: false
---

# 简介
回调某个页面的复用ID

根据页面索引回调复用ID
- @param a function 回调格式：
 ``` 
 function(number position) 
 	 ---根据页面索引返回对应的复用ID 
 end ```
- @note  采用自定义复用ID的写法后，init和fill都要注意增加对应复用的写法
