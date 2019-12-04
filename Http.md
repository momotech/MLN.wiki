# 继承关系 
> [Http](https://github.com/momotech/MLN/wiki/Http) 

# 简介
网络请求工具类

⚠️  网络使用的cache策略请参考[CachePolicy](CachePolicy.html)
网络请求的加密策略请参考[EncType](EncType.html)
网络响应体中相关key请参考[ResponseKey](ResponseKey.html)
网络错误信息中相关key请参考[ErrorKey](ErrorKey.html)

# 构造方法
 [Http()](https://github.com/momotech/MLN/wiki/Http-self-Http)
 创建Http实例对象，用于网络请求

# API
#### [setBaseUrl(string baseURL)](https://github.com/momotech/MLN/wiki/Http-self-setBaseUrl-string)
 配置根地址，可以避免每次都拼接重复的基础地址,[自定义设置BaseUrl的实现](../docs/自定义设置BaseUrl的实现.html)
⚠️  目前不支持使用此方法设置BaseUrl，如需设置baseUrl，可继承Http在协议方法中自行实现

#### [addCachePolicyFilterKey(string filterKey)](https://github.com/momotech/MLN/wiki/Http-self-addCachePolicyFilterKey-string)
 为缓存策略添加过滤参数
⚠️  具体的cache策略请参考[CachePolicy](CachePolicy.html)

#### [get(string url, [Map](https://github.com/momotech/MLN/wiki/Map) param, function callback)](https://github.com/momotech/MLN/wiki/Http-self-get-string-Map-function)
 发起GET请求
⚠️  url必须去掉host，host必须通过setBaseUrl设置

#### [post(string url, [Map](https://github.com/momotech/MLN/wiki/Map) param, function callback)](https://github.com/momotech/MLN/wiki/Http-self-post-string-Map-function)
 发起POST请求
⚠️  url必须去掉host，host必须通过setBaseUrl设置

#### [download(string url, [Map](https://github.com/momotech/MLN/wiki/Map) param, function progressCallback, function finishedCallback)](https://github.com/momotech/MLN/wiki/Http-self-download-string-Map-function-function)
 下载数据请求
⚠️  url必须去掉host，host必须通过setBaseUrl设置

#### [upload(string url, [Map](https://github.com/momotech/MLN/wiki/Map) param, [Array](https://github.com/momotech/MLN/wiki/Array) filePaths, [Array](https://github.com/momotech/MLN/wiki/Array) fileNames, function callback)](https://github.com/momotech/MLN/wiki/Http-self-upload-string-Map-Array-Array-function)
 上传数据请求

