title: File:asyncGetFileList(string a, boolean b, function c)
comments: false
---

# 简介
获取指定文件夹下所有文件/文件夹

- @param a string srcPath:源文件路径
- @param b boolean recursive:是否递归遍历子项
- @param c function function(number code, string srcPath)...end 
 code:读取状态，0: 成功, 其他失败 
 array:包含该文件夹下所有项的数组
- @version  1.2.11
