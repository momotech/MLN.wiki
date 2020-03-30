# 继承关系 
> [TableViewAdapter](https://github.com/momotech/MLN/wiki/TableViewAdapter) 

# 简介
TableView的数据源，视图初始化与事件回调适配器

该类主要用来处理TableView的数据源，视图初始化，以及事件回调。最基本的使用是rowCount，initCell，fillCellData，默认采用统一的复用ID。当有不同样式的Cell时，建议使用initCellByReuseId等方法。

# 构造方法
 [TableViewAdapter](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-TableViewAdapter)()
 构造方法

# API
#### [sectionCount](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-sectionCount-function)(function callback)
 设置组数回调

⚠️  该方法不设置，默认组数为1

#### [rowCount](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-rowCount-function)(function callback)
 设置行数回调

#### [reuseId](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-reuseId-function)(function callback)
 设置回调复用ID

⚠️  使用该方法需要配合initCellByReuseId和fillCellDataByReuseId方法,默认id写法与此方法不要同时使用

#### [initCellByReuseId](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-initCellByReuseId-string-function)(string reuseId, function callback)
 设置初始化cell的回调

⚠️  使用该方法，配合fillCellDataByReuseId和reuseId方法，注意：方法中获取cell中控件宽/高是不准确的

#### [fillCellDataByReuseId](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-fillCellDataByReuseId-string-function)(string reuseId, function callback)
 设置进行数据赋值的回调

⚠️  使用该方法，配合reuseId和initCellByReuseId方法，注意：方法中获取cell中控件宽/高是不准确的

#### [initCell](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-initCell-function)(function callback)
 设置初始化cell的回调

⚠️  注意：方法中获取cell中控件宽/高是不准确的

#### [fillCellData](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-fillCellData-function)(function callback)
 设置cell赋值的回调

⚠️  注意：方法中获取cell中控件宽/高是不准确的

#### [selectedRowByReuseId](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-selectedRowByReuseId-string-function)(string reuseId, function callback)
 点击了某行

#### [selectedRow](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-selectedRow-function)(function callback)
 设置点击cell的回调

#### [longPressRowByReuseId](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-longPressRowByReuseId-string-function)(string reuseId, function callback)
 设置某个reuseID对应cell的长按回调

#### [longPressRow](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-longPressRow-function)(function callback)
 设置cell的长按回调

#### [heightForCell](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-heightForCell-function)(function callback)
 设置返回某行的高度的回调

#### [heightForCellByReuseId](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-heightForCellByReuseId-string-function)(string reuseId, function callback)
 设置返回某行的高度的回调

#### [cellWillAppear](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-cellWillAppear-function)(function callback)
 cell将要展示的回调

⚠️  iOS端会在刚刚展示的时候就调用，Android会在完全展示后调用

#### [cellDidDisappear](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-cellDidDisappear-function)(function callback)
 cell已经消失后的回调

⚠️  注意时机问题，即该回调的调用时机是cell已经消失

#### [cellWillAppearByReuseId](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-cellWillAppearByReuseId-string-function)(string reuseId, function callback)
 cell将要展示时的回调

⚠️  需配合reuseId方法使用，iOS端会在刚刚展示的时候就调用，Android会在完全展示后调用

#### [cellDidDisappearByReuseId](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-cellDidDisappearByReuseId-string-function)(string reuseId, function callback)
 cell已经消失后的回调

⚠️  需配合reuseId方法使用

#### [showPressed](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-showPressed-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) isShow)
 点击Cell后高亮

#### [showPressed](https://github.com/momotech/MLN/wiki/TableViewAdapter-boolean-showPressed)()
 获取是否开启了高亮效果

#### [pressedColor](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-pressedColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) pressedColor)
 点击后的高亮颜色

#### [pressedColor](https://github.com/momotech/MLN/wiki/TableViewAdapter-Color-pressedColor)()
 获取高亮颜色

