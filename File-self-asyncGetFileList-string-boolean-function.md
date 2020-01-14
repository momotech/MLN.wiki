# 简介
获取指定文件夹下所有文件/文件夹

- @param srcPath string srcPath:源文件路径
- @param recursive boolean recursive:是否递归遍历子项
- @param asyncGetFileListCallback function function(number code, string srcPath)...end 
 code:读取状态，0: 成功, 其他失败 
 array:包含该文件夹下所有项的数组
