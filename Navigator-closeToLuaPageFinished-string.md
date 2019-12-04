title: Navigator:closeToLuaPageFinished(string a)
comments: false
---

# 简介
返回到某个指定lua页

可以关闭一个或多个lua页面，如果找不到指定页面就会失败
- @param a string 指定页面的标志符
- @return true 代表跳转成功，false 代表跳转失败（如未找到该页面就跳转失败等)
- @note  默认倒序查找
