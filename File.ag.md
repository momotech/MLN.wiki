[点击查看File的Demo](https://github.com/momotech/MLN/wiki/FileDemo.ag)
# 继承关系 
> [File](https://github.com/momotech/MLN/wiki/File.ag) 

# 简介
File工具类


⚠️  静态类
# API
#### [exist](https://github.com/momotech/MLN/wiki/File-boolean-exist-string)(string path)
 文件是否存在

#### [rootPath](https://github.com/momotech/MLN/wiki/File-string-rootPath)()
 获取客户端根目录

#### [isDir](https://github.com/momotech/MLN/wiki/File-boolean-isDir-string)(string path)
 是否是文件夹

#### [isFile](https://github.com/momotech/MLN/wiki/File-boolean-isFile-string)(string path)
 是否是文件

#### [syncReadString](https://github.com/momotech/MLN/wiki/File-string-syncReadString-string)(string path)
 从文件中同步读取string

#### [syncWriteFile](https://github.com/momotech/MLN/wiki/File-number-syncWriteFile-string-string)(string path, string content)
 同步写文件

#### [syncWriteMap](https://github.com/momotech/MLN/wiki/File-number-syncWriteMap-string-Map)(string path, [Map](https://github.com/momotech/MLN/wiki/Map.ag) map)
 将map内容同步写入文件

#### [syncWriteArray](https://github.com/momotech/MLN/wiki/File-number-syncWriteArray-string-Array)(string path, [Array](https://github.com/momotech/MLN/wiki/Array.ag) b)
 将array内容同步写入文件

#### [syncUnzipFile](https://github.com/momotech/MLN/wiki/File-number-syncUnzipFile-string-string)(string path, string b)
 同步解压文件

#### [asyncUnzipFile](https://github.com/momotech/MLN/wiki/File-self-asyncUnzipFile-string-string-function)(string path, string b, function callback)
 异步解压文件

#### [asyncWriteArray](https://github.com/momotech/MLN/wiki/File-self-asyncWriteArray-string-Array-function)(string path, [Array](https://github.com/momotech/MLN/wiki/Array.ag) content, function asyncWriteArrayCallback)
 异步写Array到文件中

#### [asyncWriteMap](https://github.com/momotech/MLN/wiki/File-self-asyncWriteMap-string-Map-function)(string path, [Map](https://github.com/momotech/MLN/wiki/Map.ag) content, function asyncWriteMapCallback)
 异步写Map到文件中

#### [asyncWriteFile](https://github.com/momotech/MLN/wiki/File-self-asyncWriteFile-string-string-function)(string path, string content, function asyncWriteFileCallback)
 异步写string到文件中

#### [asyncReadFile](https://github.com/momotech/MLN/wiki/File-self-asyncReadFile-<#type#>-<#type#>)([<#type#>](https://github.com/momotech/MLN/wiki/<#type#>.ag) path, [<#type#>](https://github.com/momotech/MLN/wiki/<#type#>.ag) asyncReadFileCallback)
 异步读取文件

#### [asyncReadArrayFile](https://github.com/momotech/MLN/wiki/File-self-asyncReadArrayFile-string-function)(string path, function asyncReadArrayFileCallback)
 异步读取数组文件内容

#### ~~getStorageDir()~~ [❌](https://github.com/momotech/MLN/wiki/File-self-getStorageDir)
 获取MLN存储主目录

#### [asyncCreateFile](https://github.com/momotech/MLN/wiki/File-self-asyncCreateFile-string-function)(string path, function asyncCreateFileCallback)
 创建文件

#### [asyncCreateDirs](https://github.com/momotech/MLN/wiki/File-self-asyncCreateDirs-string-function)(string path, function asyncCreateDirsCallback)
 创建文件夹

#### [asyncDelete](https://github.com/momotech/MLN/wiki/File-self-asyncDelete-string-function)(string path, function asyncDeleteCallback)
 删除文件/文件夹

#### [asyncMoveFile](https://github.com/momotech/MLN/wiki/File-self-asyncMoveFile-string-string-function)(string srcPath, string dstPath, function asyncMoveFileCallback)
 移动文件/文件夹

#### [asyncCopyFile](https://github.com/momotech/MLN/wiki/File-self-asyncCopyFile-string-string-function)(string srcPath, string dstPath, function asyncCopyFileCallback)
 拷贝文件/文件夹

#### [asyncGetFileList](https://github.com/momotech/MLN/wiki/File-self-asyncGetFileList-string-boolean-function)(string srcPath, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) recursive, function asyncGetFileListCallback)
 获取指定文件夹下所有文件/文件夹

#### [getFileInfo](https://github.com/momotech/MLN/wiki/File-Map-getFileInfo-string)(string filePath)
 获取文件属性

#### [syncMd5File](https://github.com/momotech/MLN/wiki/File-fileMd5-syncMd5File-string)(string filePath)
 同步获取文件MD5值

#### [asyncMd5File](https://github.com/momotech/MLN/wiki/File-fileMd5-asyncMd5File-string-function)(string filePath, function asyncMd5FileCallback)
 异步获取文件MD5值

