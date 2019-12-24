# 继承关系 
> [Navigator](https://github.com/momotech/MLN/wiki/Navigator) 

# 简介
页面跳转工具

此工具会根据传递的参数跳转或者关闭指定页面
# API
#### [gotoPage](https://github.com/momotech/MLN/wiki/Navigator-self-gotoPage-string-Map-AnimType)(string a, [Map](https://github.com/momotech/MLN/wiki/Map) b, [AnimType](https://github.com/momotech/MLN/wiki/AnimType) c)
 界面跳转

#### [gotoAndCloseSelf](https://github.com/momotech/MLN/wiki/Navigator-self-gotoAndCloseSelf-string-Map-AnimType)(string a, [Map](https://github.com/momotech/MLN/wiki/Map) b, [AnimType](https://github.com/momotech/MLN/wiki/AnimType) c)
 跳转指定界面同时关闭当前页面

#### [closeSelf](https://github.com/momotech/MLN/wiki/Navigator-self-closeSelf-AnimType)([AnimType](https://github.com/momotech/MLN/wiki/AnimType) a)
 关闭当前页面

#### [closeSelfWithCallback](https://github.com/momotech/MLN/wiki/Navigator-self-closeSelfWithCallback-AnimType-function)([AnimType](https://github.com/momotech/MLN/wiki/AnimType) a, function b)
 关闭自己
<br>⚠️  iOS在关闭present页面时会触发结束回调，即gotoType为1时。Android任何type都会回调,同destroy时机一致

#### [closeToLuaPageFinished](https://github.com/momotech/MLN/wiki/Navigator-boolean-closeToLuaPageFinished-string)(string a)
 返回到某个指定lua页
<br>⚠️  默认倒序查找

