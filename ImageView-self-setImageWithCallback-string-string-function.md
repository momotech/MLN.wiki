# 简介
设置图片、占位图及回调

- @param image string 支持加载网络图片，本地文件图片，工程文件图片，和原生工程内图片
- @param holder string 仅支持加载本地文件图片，工程文件图片，和原生工程内图片
- @param callback function 图片加载结果回调，格式为：
```
function(success, error, imgURL)
	--- success为boolean，加载是否成功
	--- error为string，加载失败的信息
	--- imgURL为string，请求的图片地址
end
```

