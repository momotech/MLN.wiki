title: Http:setBaseUrl(string baseURL)
comments: false
---

# 简介
配置根地址，可以避免每次都拼接重复的基础地址,[自定义设置BaseUrl的实现](../docs/自定义设置BaseUrl的实现.html)

- @param baseURL string 根地址
- @return 返回http对象本身
⚠️  目前不支持使用此方法设置BaseUrl，如需设置baseUrl，可继承Http在协议方法中自行实现
