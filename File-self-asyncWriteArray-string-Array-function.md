# 简介
异步写Array到文件中

- @param path string path:写入文件路径
- @param content Array content:写入文件内容
- @param asyncWriteArrayCallback function function(number code,String sourcePath)...end 
 code:解压结果，0 成功，其他失败 
 sourcePath:待解压文件路径
