# 继承关系 
> [File](https://github.com/momotech/MLN/wiki/File) 

# 简介
File工具类

⚠️  静态类
# API
#### [exist(string a)](https://github.com/momotech/MLN/wiki/File-boolean-exist-string)
 文件是否存在

#### [rootPath()](https://github.com/momotech/MLN/wiki/File-string-rootPath)
 获取客户端根目录

#### [isDir(string a)](https://github.com/momotech/MLN/wiki/File-boolean-isDir-string)
 是否是文件夹

#### [isFile(string a)](https://github.com/momotech/MLN/wiki/File-boolean-isFile-string)
 是否是文件

#### [syncReadString(string a)](https://github.com/momotech/MLN/wiki/File-string-syncReadString-string)
 从文件中同步读取string

#### [syncWriteFile(string a, string b)](https://github.com/momotech/MLN/wiki/File-number-syncWriteFile-string-string)
 同步写文件

#### [syncWriteMap(string a, [Map](https://github.com/momotech/MLN/wiki/Map) b)](https://github.com/momotech/MLN/wiki/File-number-syncWriteMap-string-Map)
 将map内容同步写入文件

#### [syncWriteArray(string a, [Array](https://github.com/momotech/MLN/wiki/Array) b)](https://github.com/momotech/MLN/wiki/File-number-syncWriteArray-string-Array)
 将array内容同步写入文件

#### [syncUnzipFile(string a, string b)](https://github.com/momotech/MLN/wiki/File-number-syncUnzipFile-string-string)
 同步解压文件

#### [asyncUnzipFile(string a, string b, function c)](https://github.com/momotech/MLN/wiki/File-self-asyncUnzipFile-string-string-function)
 异步解压文件

#### [asyncWriteArray(string a, [Array](https://github.com/momotech/MLN/wiki/Array) b, function c)](https://github.com/momotech/MLN/wiki/File-self-asyncWriteArray-string-Array-function)
 异步写Array到文件中

#### [asyncWriteMap(string a, [Map](https://github.com/momotech/MLN/wiki/Map) b, function c)](https://github.com/momotech/MLN/wiki/File-self-asyncWriteMap-string-Map-function)
 异步写Map到文件中

#### [asyncWriteFile(string a, string b, function c)](https://github.com/momotech/MLN/wiki/File-self-asyncWriteFile-string-string-function)
 异步写string到文件中

#### [asyncReadFile([<#type#>](https://github.com/momotech/MLN/wiki/<#type#>) a, [<#type#>](https://github.com/momotech/MLN/wiki/<#type#>) b)](https://github.com/momotech/MLN/wiki/File-self-asyncReadFile-<#type#>-<#type#>)
 异步读取文件

#### [asyncReadArrayFile(string a, function b)](https://github.com/momotech/MLN/wiki/File-self-asyncReadArrayFile-string-function)
 异步读取数组文件内容

#### ~~getStorageDir()~~ [❌](https://github.com/momotech/MLN/wiki/File-self-getStorageDir)
 获取MLN存储主目录
@version  1.2.11

#### [asyncCreateFile(string a, function b)](https://github.com/momotech/MLN/wiki/File-self-asyncCreateFile-string-function)
 创建文件
@version  1.2.11

#### [asyncCreateDirs(string a, function b)](https://github.com/momotech/MLN/wiki/File-self-asyncCreateDirs-string-function)
 创建文件夹
@version  1.2.11

#### [asyncDelete(string a, function b)](https://github.com/momotech/MLN/wiki/File-self-asyncDelete-string-function)
 删除文件/文件夹
@version  1.2.11

#### [asyncMoveFile(string a, string b, function c)](https://github.com/momotech/MLN/wiki/File-self-asyncMoveFile-string-string-function)
 移动文件/文件夹
@version  1.2.11

#### [asyncCopyFile(string a, string b, function c)](https://github.com/momotech/MLN/wiki/File-self-asyncCopyFile-string-string-function)
 拷贝文件/文件夹
@version  1.2.11

#### [asyncGetFileList(string a, [boolean](https://github.com/momotech/MLN/wiki/boolean) b, function c)](https://github.com/momotech/MLN/wiki/File-self-asyncGetFileList-string-boolean-function)
 获取指定文件夹下所有文件/文件夹
@version  1.2.11

#### [getFileInfo(string a)](https://github.com/momotech/MLN/wiki/File-Map-getFileInfo-string)
 获取文件属性
@version  1.2.11

#### [syncMd5File(string a)](https://github.com/momotech/MLN/wiki/File-fileMd5-syncMd5File-string)
 同步获取文件MD5值
@version  1.2.11

#### [asyncMd5File(string a, function b)](https://github.com/momotech/MLN/wiki/File-fileMd5-asyncMd5File-string-function)
 异步获取文件MD5值
@version  1.2.11

