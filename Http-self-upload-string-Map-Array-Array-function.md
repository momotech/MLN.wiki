title: Http:upload(string url, Map param, Array filePaths, Array fileNames, function callback)
comments: false
---

# 简介
上传数据请求

- @param url string url地址，如果设置了BaseURL可以只填写path
- @param param Map 请求使用到的所有参数，可以是Map
- @param filePaths Array 文件路径数组
- @param fileNames Array 文件名字数组
- @param callback function 网络结果回调方法，格式为：
```
function(success, response, error)
	--- success为boolean，请求是否成功
	--- response为Map，网络响应数据
	--- error为Map，请求失败的信息
end
```
- @return 返回http对象本身
