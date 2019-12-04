title: CachePolicy
comments: false
---

简介
缓存策略



# 枚举值
#### CACHE_ONLY
只读缓存

#### REFRESH_CACHE_BY_API
刷新网络后数据加入缓存

#### API_ONLY
不使用缓存,只从网络更新数据

#### CACHE_THEN_API
先使用缓存，随后请求网络更新请求

#### CACHE_OR_API
优先使用缓存，无法找到缓存时才连网更新

