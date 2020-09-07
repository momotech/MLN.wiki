[点击查看Link的Demo](https://github.com/momotech/MLN/wiki/LinkDemo.ag)
# 继承关系 
> [Link](https://github.com/momotech/MLN/wiki/Link.ag) 

# 简介
页面跳转

# API
#### [register](https://github.com/momotech/MLN/wiki/Link-self-register-string-string)(string key, string class_name)
 为页面设置别名key

#### [link](https://github.com/momotech/MLN/wiki/Link-self-link-string-Map-number-function)(string class_name, [Map](https://github.com/momotech/MLN/wiki/Map.ag) params, number animType, function callback)
 页面跳转

#### [linkLua](https://github.com/momotech/MLN/wiki/Link-self-linkLua-string-Map-number-function)(string class_name, [Map](https://github.com/momotech/MLN/wiki/Map.ag) params, number animType, function callback)
 页面跳转

#### [close](https://github.com/momotech/MLN/wiki/Link-self-close-number-Map)(number animType, [Map](https://github.com/momotech/MLN/wiki/Map.ag) params)
 关闭当前页面

#### [getParams](https://github.com/momotech/MLN/wiki/Link-table-getParams)()
 上个界面传递过来的值

