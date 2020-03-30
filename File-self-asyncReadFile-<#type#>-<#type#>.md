# 简介
异步读取文件

- @param path <#type#> path:文件路径
- @param asyncReadFileCallback <#type#> function(number code, string fileContent)...end 
 code:读取状态，0: 成功, 其他失败 
 fileContent:读取的文件内容
