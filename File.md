[点击查看File的Demo](https://github.com/momotech/MLN/wiki/FileDemo.lua)
# 继承关系 
> [File](https://github.com/momotech/MLN/wiki/File) 

# 简介
File工具类

⚠️  静态类
# API
#### [exist](https://github.com/momotech/MLN/wiki/File-boolean-exist-string)(string a)
 文件是否存在

#### [rootPath](https://github.com/momotech/MLN/wiki/File-string-rootPath)()
 获取客户端根目录

#### [isDir](https://github.com/momotech/MLN/wiki/File-boolean-isDir-string)(string a)
 是否是文件夹

#### [isFile](https://github.com/momotech/MLN/wiki/File-boolean-isFile-string)(string a)
 是否是文件

#### [syncReadString](https://github.com/momotech/MLN/wiki/File-string-syncReadString-string)(string a)
 从文件中同步读取string

#### [syncWriteFile](https://github.com/momotech/MLN/wiki/File-number-syncWriteFile-string-string)(string a, string b)
 同步写文件

#### [syncWriteMap](https://github.com/momotech/MLN/wiki/File-number-syncWriteMap-string-Map)(string a, [Map](https://github.com/momotech/MLN/wiki/Map) b)
 将map内容同步写入文件

#### [syncWriteArray](https://github.com/momotech/MLN/wiki/File-number-syncWriteArray-string-Array)(string a, [Array](https://github.com/momotech/MLN/wiki/Array) b)
 将array内容同步写入文件

#### [syncUnzipFile](https://github.com/momotech/MLN/wiki/File-number-syncUnzipFile-string-string)(string a, string b)
 同步解压文件

#### [asyncUnzipFile](https://github.com/momotech/MLN/wiki/File-self-asyncUnzipFile-string-string-function)(string a, string b, function c)
 异步解压文件

#### [asyncWriteArray](https://github.com/momotech/MLN/wiki/File-self-asyncWriteArray-string-Array-function)(string a, [Array](https://github.com/momotech/MLN/wiki/Array) b, function c)
 异步写Array到文件中

#### [asyncWriteMap](https://github.com/momotech/MLN/wiki/File-self-asyncWriteMap-string-Map-function)(string a, [Map](https://github.com/momotech/MLN/wiki/Map) b, function c)
 异步写Map到文件中

#### [asyncWriteFile](https://github.com/momotech/MLN/wiki/File-self-asyncWriteFile-string-string-function)(string a, string b, function c)
 异步写string到文件中

#### [asyncReadFile](https://github.com/momotech/MLN/wiki/File-self-asyncReadFile-<#type#>-<#type#>)([<#type#>](https://github.com/momotech/MLN/wiki/<#type#>) a, [<#type#>](https://github.com/momotech/MLN/wiki/<#type#>) b)
 异步读取文件

#### [asyncReadArrayFile](https://github.com/momotech/MLN/wiki/File-self-asyncReadArrayFile-string-function)(string a, function b)
 异步读取数组文件内容

#### ~~getStorageDir()~~ [❌](https://github.com/momotech/MLN/wiki/File-self-getStorageDir)
 获取MLN存储主目录
@version  1.2.11

#### [asyncCreateFile](https://github.com/momotech/MLN/wiki/File-self-asyncCreateFile-string-function)(string a, function b)
 创建文件
@version  1.2.11

#### [asyncCreateDirs](https://github.com/momotech/MLN/wiki/File-self-asyncCreateDirs-string-function)(string a, function b)
 创建文件夹
@version  1.2.11

#### [asyncDelete](https://github.com/momotech/MLN/wiki/File-self-asyncDelete-string-function)(string a, function b)
 删除文件/文件夹
@version  1.2.11

#### [asyncMoveFile](https://github.com/momotech/MLN/wiki/File-self-asyncMoveFile-string-string-function)(string a, string b, function c)
 移动文件/文件夹
@version  1.2.11

#### [asyncCopyFile](https://github.com/momotech/MLN/wiki/File-self-asyncCopyFile-string-string-function)(string a, string b, function c)
 拷贝文件/文件夹
@version  1.2.11

#### [asyncGetFileList](https://github.com/momotech/MLN/wiki/File-self-asyncGetFileList-string-boolean-function)(string a, [boolean](https://github.com/momotech/MLN/wiki/boolean) b, function c)
 获取指定文件夹下所有文件/文件夹
@version  1.2.11

#### [getFileInfo](https://github.com/momotech/MLN/wiki/File-Map-getFileInfo-string)(string a)
 获取文件属性
@version  1.2.11

#### [syncMd5File](https://github.com/momotech/MLN/wiki/File-fileMd5-syncMd5File-string)(string a)
 同步获取文件MD5值
@version  1.2.11

#### [asyncMd5File](https://github.com/momotech/MLN/wiki/File-fileMd5-asyncMd5File-string-function)(string a, function b)
 异步获取文件MD5值
@version  1.2.11

