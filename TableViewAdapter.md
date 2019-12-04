# 继承关系 
> [TableViewAdapter](https://github.com/momotech/MLN/wiki/TableViewAdapter) 

# 简介
TableView的数据源，视图初始化与事件回调适配器

该类主要用来处理TableView的数据源，视图初始化，以及事件回调。最基本的使用是rowCount，initCell，fillCellData，默认采用统一的复用ID。当有不同样式的Cell时，建议使用initCellByReuseId等方法。

# 构造方法
 [TableViewAdapter()](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-TableViewAdapter)
 构造方法

# API
#### [sectionCount(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-sectionCount-function)
 设置组数回调
⚠️  该方法不设置，默认组数为1

#### [rowCount(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-rowCount-function)
 设置行数回调

#### [reuseId(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-reuseId-function)
 设置回调复用ID
⚠️  使用该方法需要配合initCellByReuseId和fillCellDataByReuseId方法,默认id写法与此方法不要同时使用

#### [initCellByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-initCellByReuseId-string-function)
 设置初始化cell的回调
⚠️  使用该方法，配合fillCellDataByReuseId和reuseId方法，注意：方法中获取cell中控件宽/高是不准确的

#### [fillCellDataByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-fillCellDataByReuseId-string-function)
 设置进行数据赋值的回调
⚠️  使用该方法，配合reuseId和initCellByReuseId方法，注意：方法中获取cell中控件宽/高是不准确的

#### [initCell(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-initCell-function)
 设置初始化cell的回调
⚠️  注意：方法中获取cell中控件宽/高是不准确的

#### [fillCellData(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-fillCellData-function)
 设置cell赋值的回调
⚠️  注意：方法中获取cell中控件宽/高是不准确的

#### [selectedRowByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-selectedRowByReuseId-string-function)
 点击了某行

#### [selectedRow(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-selectedRow-function)
 设置点击cell的回调

#### [longPressRowByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-longPressRowByReuseId-string-function)
 设置某个reuseID对应cell的长按回调

#### [longPressRow(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-longPressRow-function)
 设置cell的长按回调

#### [heightForCell(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-heightForCell-function)
 设置返回某行的高度的回调

#### [heightForCellByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-heightForCellByReuseId-string-function)
 设置返回某行的高度的回调

#### [cellWillAppear(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-cellWillAppear-function)
 cell将要展示的回调
⚠️  iOS端会在刚刚展示的时候就调用，Android会在完全展示后调用

#### [cellDidDisappear(function a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-cellDidDisappear-function)
 cell已经消失后的回调
⚠️  注意时机问题，即该回调的调用时机是cell已经消失

#### [cellWillAppearByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-cellWillAppearByReuseId-string-function)
 cell将要展示时的回调
⚠️  需配合reuseId方法使用，iOS端会在刚刚展示的时候就调用，Android会在完全展示后调用

#### [cellDidDisappearByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-cellDidDisappearByReuseId-string-function)
 cell已经消失后的回调
⚠️  需配合reuseId方法使用

#### [showPressed([boolean](https://github.com/momotech/MLN/wiki/boolean) a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-showPressed-boolean)
 点击Cell后高亮

#### [showPressed()](https://github.com/momotech/MLN/wiki/TableViewAdapter-boolean-showPressed)
 获取是否开启了高亮效果

#### [pressedColor([Color](https://github.com/momotech/MLN/wiki/Color) a)](https://github.com/momotech/MLN/wiki/TableViewAdapter-self-pressedColor-Color)
 点击后的高亮颜色

#### [pressedColor()](https://github.com/momotech/MLN/wiki/TableViewAdapter-Color-pressedColor)
 获取高亮颜色

