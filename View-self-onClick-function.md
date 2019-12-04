title: View:onClick(function callback)
comments: false
---

# 简介
设置点击事件回调

- @param callback function 回调格式：
 ``` 
 function() 
 end ```
⚠️  iOS采用的是手势监听，所以要注意事件冲突，在冲突时可使用touchEnd方法
