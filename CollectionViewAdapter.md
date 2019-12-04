# 继承关系 
> [CollectionViewAdapter](https://github.com/momotech/MLN/wiki/CollectionViewAdapter) 

# 简介
CollectionViewAdapter作为VIew以及该View的数据的桥梁，提供数据项的访问以及为每个数据项创建View


# 构造方法
 [CollectionViewAdapter()](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-CollectionViewAdapter-CollectionViewAdapter)
 构造方法

# API
#### [sectionCount(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-sectionCount-function)
 设置section数量回调

#### [rowCount(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-rowCount-function)
 根据section设置row数量回调

#### [reuseId(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-reuseId-function)
 设置不同类型cell的id回调
⚠️  当存在多种类型cell时，reuseId方法与initCellByReusedId、fillCellDataByReuseId等方法配合使用

#### [initCellByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-initCellByReuseId-string-function)
 根据reuseId设置初始化cell的回调
⚠️  当存在多种类型cell时，此方法与reuseId方法配合使用；注意：方法中获取cell中控件宽/高是不准确的

#### [fillCellDataByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-fillCellDataByReuseId-string-function)
 根据reuseId设置初始化cell数据的回调
⚠️  当存在多种类型cell时，此方法与reuseId方法配合使用;注意：方法中获取cell中控件宽/高是不准确的

#### [initCell(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-initCell-function)
 设置初始化cell的回调
⚠️  当仅存在一种cell时，使用此方法；注意：方法中获取cell中控件宽/高是不准确的

#### [fillCellData(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-fillCellData-function)
 设置初始化cell数据的回调
⚠️  当仅存在一种cell时，使用此方法；注意：方法中获取cell中控件宽/高是不准确的

#### [selectedRowByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-selectedRowByReuseId-string-function)
 根据reuseid设置点击cell的回调

#### [selectedRow(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-selectedRow-function)
 设置点击cell的回调

#### [longPressRowByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-longPressRowByReuseId-string-function)
 设置某个reuseID对应cell的长按回调

#### [longPressRow(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-longPressRow-function)
 设置cell的长按回调

#### [sizeForCell(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-sizeForCell-function)
 设置cell大小的回调

#### [sizeForCellByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-sizeForCellByReuseId-string-function)
 根据reuseid设置cell大小的回调

#### [cellWillAppear(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-cellWillAppear-function)
 设置cell将要显示的回调

#### [cellDidDisappear(function a)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-cellDidDisappear-function)
 设置cell消失回调

#### [cellWillAppearByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-cellWillAppearByReuseId-string-function)
 设置指定类型cell将要显示的回调

#### [cellDidDisappearByReuseId(string a, function b)](https://github.com/momotech/MLN/wiki/CollectionViewAdapter-self-cellDidDisappearByReuseId-string-function)
 设置指定类型cell消失回调

