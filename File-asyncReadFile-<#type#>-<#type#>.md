title: File:asyncReadFile(<#type#> a, <#type#> b)
comments: false
---

# 简介
异步读取文件

- @param a <#type#> path:文件路径
- @param b <#type#> function(number code, string fileContent)...end 
 code:读取状态，0: 成功, 其他失败 
 fileContent:读取的文件内容
