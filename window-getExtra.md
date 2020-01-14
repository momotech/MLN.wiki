title: window:getExtra()
comments: false
---

# 简介
获取在原生业务中为lua设置的拓展参数

该方法可用的前提是在唤起lua业务前，调用lua instance的setExtraData方法将业务需要的拓展数据赋值给window，供lua业务在执行时获取
- @return 返回一个封装有各类参数的字典
