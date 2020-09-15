[点击查看List的Demo](https://github.com/momotech/MLN/wiki/ListDemo.ag)
# 继承关系 
> [List](https://github.com/momotech/MLN/wiki/List.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
列表数据展示控件，内容可复用

该控件使用复用的方式加载列表数据，根据数据源组数个数进行回调。支持上拉加载更多，下拉刷新数据。在上拉加载更多数据时，建议必要使用reloadData进行数据刷新，要采用局部刷新的方式进行刷新，效率会更高。

⚠️  当cell的样式一致时，使用默认初始化方法即可，当cell样式较多时，要采用复用ID的形式进行初始化和赋值操作。

# 构造方法
 [List](https://github.com/momotech/MLN/wiki/List-self-List)()
 构造方法

 [List](https://github.com/momotech/MLN/wiki/List-self-List-table)([table](https://github.com/momotech/MLN/wiki/table.ag) sourceData)
 构造方法

⚠️  绑定数据源

# API
#### [ID](https://github.com/momotech/MLN/wiki/List-self-ID-string)(string id)
 设置视图id

#### [bind](https://github.com/momotech/MLN/wiki/List-self-bind-function)(function func)
 绑定函数

#### [bindData](https://github.com/momotech/MLN/wiki/List-self-bindData-table)([table](https://github.com/momotech/MLN/wiki/table.ag) sourceData)
 绑定数据

#### [bindCell](https://github.com/momotech/MLN/wiki/List-self-bindCell-function)(function func)
 绑定cell

#### [loadThreshold](https://github.com/momotech/MLN/wiki/List-self-loadThreshold-number)(number threshold)
 设置加载更多的阈值，默认为0，取值范围0~1

⚠️  eg：0.5表示还剩一半屏幕高度的页面还未显示时，就触发setLoadingCallback回调

#### [loadThreshold](https://github.com/momotech/MLN/wiki/List-number-loadThreshold)()
 获取当前预加载的阈值

#### [contentOffset](https://github.com/momotech/MLN/wiki/List-self-contentOffset-Point)([Point](https://github.com/momotech/MLN/wiki/Point.ag) offset)
 设置内容偏移量

⚠️  contentOffset，即内容偏移量，我们把List内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [contentOffset](https://github.com/momotech/MLN/wiki/List-Point-contentOffset)()
 获取内容偏移量坐标

⚠️  contentOffset，即内容偏移量，我们把List内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [showScrollIndicator](https://github.com/momotech/MLN/wiki/List-self-showScrollIndicator-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) show)
 设置是否展示滚动指示器

⚠️  Android部分场景，指示器位置不能划到底部

#### [reloadData](https://github.com/momotech/MLN/wiki/List-self-reloadData)()
 重新回调所有的cell高度，并回调当前屏幕上cell的init和filData方法

⚠️  在数据量特别大的情况下，当数据量较大并且使用heightForCell回调高度时，注意涉及到需要计算的高度要使用lua table进行缓存

#### [reloadAtRow](https://github.com/momotech/MLN/wiki/List-self-reloadAtRow-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) animated)
 刷新某一行的数据

⚠️  动画效果仅ios有效，并且使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个

#### [reloadAtSection](https://github.com/momotech/MLN/wiki/List-self-reloadAtSection-number-boolean)(number section, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) animated)
 刷新某个组里所有行的数据

⚠️  动画效果仅ios有效，并且使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个

#### [scrollToTop](https://github.com/momotech/MLN/wiki/List-self-scrollToTop-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) animated)
 滚动到控件的顶部

#### [scrollToCell](https://github.com/momotech/MLN/wiki/List-self-scrollToCell-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) animated)
 滚动到某个cell

#### [deleteCellAtRow](https://github.com/momotech/MLN/wiki/List-self-deleteCellAtRow-number-number)(number row, number section)
 删除某行cell

#### [insertCellAtRow](https://github.com/momotech/MLN/wiki/List-self-insertCellAtRow-number-number)(number row, number section)
 在指定位置插入cell

#### [deleteCellsAtSection](https://github.com/momotech/MLN/wiki/List-self-deleteCellsAtSection-number-number-number)(number section, number startRow, number endRow)
 删除指定位置的cell

#### [insertCellsAtSection](https://github.com/momotech/MLN/wiki/List-self-insertCellsAtSection-number-number-number)(number section, number startRow, number endRow)
 在指定位置插入cell

#### [insertRow](https://github.com/momotech/MLN/wiki/List-self-insertRow-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) animated)
 在指定位置插入cell

#### [deleteRow](https://github.com/momotech/MLN/wiki/List-self-deleteRow-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) animated)
 删除指定位置的cell

#### [insertRowsAtSection](https://github.com/momotech/MLN/wiki/List-self-insertRowsAtSection-number-number-number-boolean)(number section, number startRow, number endRow, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) animated)
 在指定位置范围插入cell

#### [deleteRowsAtSection](https://github.com/momotech/MLN/wiki/List-self-deleteRowsAtSection-number-number-number-boolean)(number section, number startRow, number endRow, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) animated)
 在指定位置范围删除cell

#### [isStartPosition](https://github.com/momotech/MLN/wiki/List-boolean-isStartPosition)()
 是否在最顶端

#### [refreshEnable](https://github.com/momotech/MLN/wiki/List-self-refreshEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 设置是否开启下拉刷新功能

⚠️  需要确保对应刷新的handler已经添加,在刷新过程中关闭会导致视图抖动

#### [refreshEnable](https://github.com/momotech/MLN/wiki/List-boolean-refreshEnable)()
 获取是否开启了下拉刷新功能，默认false

#### [isRefreshing](https://github.com/momotech/MLN/wiki/List-boolean-isRefreshing)()
 获取当前是否正在刷新中

#### [startRefreshing](https://github.com/momotech/MLN/wiki/List-self-startRefreshing)()
 开始刷新动作

#### [stopRefreshing](https://github.com/momotech/MLN/wiki/List-self-stopRefreshing)()
 停止刷新动作

#### [refresh](https://github.com/momotech/MLN/wiki/List-self-refresh-function)(function callback)
 设置触发了下拉刷新的回调

#### [loadEnable](https://github.com/momotech/MLN/wiki/List-self-loadEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 设置是否开启上拉加载更多

⚠️  默认false，需要增加刷新对应的handler处理,在加载过程中关闭会导致视图抖动

#### [loadEnable](https://github.com/momotech/MLN/wiki/List-boolean-loadEnable)()
 获取当前是否开启了上拉加载更多功能

#### [isLoading](https://github.com/momotech/MLN/wiki/List-boolean-isLoading)()
 获取是否正在上拉加载中

#### [stopLoading](https://github.com/momotech/MLN/wiki/List-self-stopLoading)()
 停止加载更多的动作

#### [noMoreData](https://github.com/momotech/MLN/wiki/List-self-noMoreData)()
 触发没有更多数据，在List的底部会展示没有更多数据的提示

#### [resetLoading](https://github.com/momotech/MLN/wiki/List-self-resetLoading)()
 去除“没有更多数据”的状态，将状态变成普通状态

#### [loadError](https://github.com/momotech/MLN/wiki/List-self-loadError)()
 触发加载失败

#### [setOffsetWithAnim](https://github.com/momotech/MLN/wiki/List-self-setOffsetWithAnim-Point)([Point](https://github.com/momotech/MLN/wiki/Point.ag) offset)
 滚动到指定位置

⚠️  iOS可用, android sdk version >= 1.5.0可用

#### [load](https://github.com/momotech/MLN/wiki/List-self-load-function)(function callback)
 设置触发了加载更多的回调

#### [cellWithSectionRow](https://github.com/momotech/MLN/wiki/List-table-cellWithSectionRow-number-number)(number section, number row)
 返回指定位置的cell, 只对屏幕内cell有效

#### [visibleCells](https://github.com/momotech/MLN/wiki/List-Array-visibleCells)()
 返回当前屏幕展示的所有cell

#### [setScrollEnable](https://github.com/momotech/MLN/wiki/List-self-setScrollEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 设置是否可以滚动

#### [i_bounces](https://github.com/momotech/MLN/wiki/List-self-i_bounces-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) bounces)
 设置是否开启弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounces](https://github.com/momotech/MLN/wiki/List-boolean-i_bounces)()
 获取是否开启弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/List-self-i_bounceVertical-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) bounces)
 设置是否开启垂直弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/List-boolean-i_bounceVertical)()
 获取是否开启垂直弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [cellSelected](https://github.com/momotech/MLN/wiki/List-self-cellSelected-function)(function callback)
 点击某行

#### [cellLongPress](https://github.com/momotech/MLN/wiki/List-self-cellLongPress-function)(function callback)
 长按某行

#### [cellWillAppear](https://github.com/momotech/MLN/wiki/List-self-cellWillAppear-function)(function callback)
 cell将要展示的回调

#### [cellDidDisappear](https://github.com/momotech/MLN/wiki/List-self-cellDidDisappear-function)(function callback)
 cell已经消失后的回调

#### [cellReuseId](https://github.com/momotech/MLN/wiki/List-self-cellReuseId-function)(function callback)
 设置回调复用ID

#### [scrollBegin](https://github.com/momotech/MLN/wiki/List-self-scrollBegin-function)(function callback)
 设置开始滚动回调

#### [scrolling](https://github.com/momotech/MLN/wiki/List-self-scrolling-function)(function callback)
 设置滚动中回调

#### [endDragging](https://github.com/momotech/MLN/wiki/List-self-endDragging-function)(function callback)
 设置拖拽结束回调，即拖动结束手指离开屏幕的瞬间

#### [startDecelerating](https://github.com/momotech/MLN/wiki/List-self-startDecelerating-function)(function callback)
 设置滚动开始减速的回调

#### [scrollEnd](https://github.com/momotech/MLN/wiki/List-self-scrollEnd-function)(function callback)
 设置滚动结束回调

#### [showPressed](https://github.com/momotech/MLN/wiki/List-self-showPressed-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isShow)
 点击Cell后高亮

#### [showPressed](https://github.com/momotech/MLN/wiki/List-boolean-showPressed)()
 获取是否开启了高亮效果

#### [pressedColor](https://github.com/momotech/MLN/wiki/List-self-pressedColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color.ag) pressedColor)
 点击后的高亮颜色

#### [pressedColor](https://github.com/momotech/MLN/wiki/List-Color-pressedColor)()
 获取高亮颜色

#### [setScrollWillEndDraggingCallback](https://github.com/momotech/MLN/wiki/List-self-setScrollWillEndDraggingCallback-function)(function func)
 监听手势松开，返回y方向的惯性速率。velocityY:y方向速率。正数为向上滑动、负数为向下滑动。y=0视为慢速滑动，绝对值越大速率越大

#### [visibleCellsRows](https://github.com/momotech/MLN/wiki/List-table-visibleCellsRows)()
 获取屏幕中所有可见cell的row下标

