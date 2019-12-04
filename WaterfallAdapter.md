# 继承关系 
> [WaterfallAdapter](https://github.com/momotech/MLN/wiki/WaterfallAdapter) <font color=#FF1493 >extends</font> [CollectionViewAdapter](https://github.com/momotech/MLN/wiki/CollectionViewAdapter) 

# 简介
数据源及事件回调适配器

数据源方法
⚠️  继承了CollectionViewAdapter所有方法

# 构造方法
 [WaterfallAdapter()](https://github.com/momotech/MLN/wiki/WaterfallAdapter-WaterfallAdapter-WaterfallAdapter)
 构造方法

# API
#### [initHeader(function a)](https://github.com/momotech/MLN/wiki/WaterfallAdapter-self-initHeader-function)
 设置初始化Header的回调
⚠️  WaterfallView 只有一个header

#### [fillHeaderData(function a)](https://github.com/momotech/MLN/wiki/WaterfallAdapter-self-fillHeaderData-function)
 设置初始化header数据的回调
⚠️  WaterfallView 只有一个header

#### [heightForHeader(function a)](https://github.com/momotech/MLN/wiki/WaterfallAdapter-self-heightForHeader-function)
 回调header高度
⚠️  用的时候记得这些参数索引都是从1开始

#### [headerValid(function a)](https://github.com/momotech/MLN/wiki/WaterfallAdapter-self-headerValid-function)
 回调header是否有效

#### [heightForCell(function a)](https://github.com/momotech/MLN/wiki/WaterfallAdapter-self-heightForCell-function)
 回调cell高度
⚠️  用的时候记得这些参数索引都是从1开始

#### [headerWillAppear(function a)](https://github.com/momotech/MLN/wiki/WaterfallAdapter-self-headerWillAppear-function)
 header视图将要显示的回调

#### [headerDidDisappear(function a)](https://github.com/momotech/MLN/wiki/WaterfallAdapter-self-headerDidDisappear-function)
 header已经消失的回调

