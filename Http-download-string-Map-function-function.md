title: Http:download(string a, Map b, function c, function d)
comments: false
---

# 简介
测试方法

- @param a string url地址，如果设置了BaseURL可以只填写path
- @param b Map 请求使用到的所有参数，可以是Map
- @param c function 下载进度回调，格式为：
```
function(progress)
	--- progress为number，当前的进度
end```

- @param d function 网络结果回调方法，格式为：
```
function(success, response, error)
	--- success为boolean，请求是否成功
	--- response为Map，网络响应数据
	--- error为Map，请求失败的信息
end```

- @return 返回http对象本身
