# 继承关系 
> [CollectionViewAdapter](https://github.com/momotech/MLN/wiki/CollectionViewAdapter) 

# 简介
CollectionViewAdapter作为VIew以及该View的数据的桥梁，提供数据项的访问以及为每个数据项创建View


# 构造方法
 [CollectionViewAdapter](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-CollectionViewAdapter-CollectionViewAdapter)()
 构造方法

# API
#### [sectionCount](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-sectionCount-function)(function sectionCountCallback)
 设置section数量回调

#### [rowCount](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-rowCount-function)(function rowCountCallback)
 根据section设置row数量回调

#### [reuseId](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-reuseId-function)(function reuseIdCallback)
 设置不同类型cell的id回调

⚠️  当存在多种类型cell时，reuseId方法与initCellByReusedId、fillCellDataByReuseId等方法配合使用

#### [initCellByReuseId](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-initCellByReuseId-string-function)(string reuseId, function initCellByReuseIdCallback)
 根据reuseId设置初始化cell的回调

⚠️  当存在多种类型cell时，此方法与reuseId方法配合使用；注意：方法中获取cell中控件宽/高是不准确的

#### [fillCellDataByReuseId](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-fillCellDataByReuseId-string-function)(string reuseId, function fillCellDataByReuseIdCallback)
 根据reuseId设置初始化cell数据的回调

⚠️  当存在多种类型cell时，此方法与reuseId方法配合使用;注意：方法中获取cell中控件宽/高是不准确的

#### [initCell](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-initCell-function)(function initCellCallback)
 设置初始化cell的回调

⚠️  当仅存在一种cell时，使用此方法；注意：方法中获取cell中控件宽/高是不准确的

#### [fillCellData](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-fillCellData-function)(function fillCellDataCallback)
 设置初始化cell数据的回调

⚠️  当仅存在一种cell时，使用此方法；注意：方法中获取cell中控件宽/高是不准确的

#### [selectedRowByReuseId](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-selectedRowByReuseId-string-function)(string reuseId, function selectedRowByReuseIdCallback)
 根据reuseid设置点击cell的回调

#### [selectedRow](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-selectedRow-function)(function selectedRowCallback)
 设置点击cell的回调

#### [longPressRowByReuseId](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-longPressRowByReuseId-string-function)(string reuseId, function longPressRowByReuseIdCallback)
 设置某个reuseID对应cell的长按回调

#### [longPressRow](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-longPressRow-function)(function longPressRowCallback)
 设置cell的长按回调

#### [sizeForCell](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-sizeForCell-function)(function sizeForCellCallback)
 设置cell大小的回调

#### [sizeForCellByReuseId](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-sizeForCellByReuseId-string-function)(string reuseId, function sizeForCellByReuseIdCallback)
 根据reuseid设置cell大小的回调

#### [cellWillAppear](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-cellWillAppear-function)(function appearCallback)
 设置cell将要显示的回调

#### [cellDidDisappear](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-cellDidDisappear-function)(function disappearCallback)
 设置cell消失回调

#### [cellWillAppearByReuseId](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-cellWillAppearByReuseId-string-function)(string reuseId, function appearByReuseIdCallback)
 设置指定类型cell将要显示的回调

#### [cellDidDisappearByReuseId](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-cellDidDisappearByReuseId-string-function)(string reuseId, function disappearByReuseIdCallback)
 设置指定类型cell消失回调

