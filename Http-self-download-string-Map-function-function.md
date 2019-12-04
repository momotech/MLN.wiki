title: Http:download(string url, Map param, function progressCallback, function finishedCallback)
comments: false
---

# 简介
下载数据请求

- @param url string url地址，如果设置了BaseURL可以只填写path
- @param param Map 请求使用到的所有参数，可以是Map
- @param progressCallback function 下载进度回调，格式为：
```
function(number progress, number total)
	--- progress:当前的进度
	--- total:文件总长度
end
```
- @param finishedCallback function 网络结果回调方法，格式为：
```
function(success, response, error)
	--- success为boolean，请求是否成功
	--- response为Map，网络响应数据
	--- error为Map，请求失败的信息
end
```
- @return 返回http对象本身
⚠️  url必须去掉host，host必须通过setBaseUrl设置
