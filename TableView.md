[点击查看TableView的Demo](https://github.com/momotech/MLN/wiki/TableViewDemo.lua)
# 继承关系 
> [TableView](https://github.com/momotech/MLN/wiki/TableView) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
列表数据展示控件，内容可复用

该控件使用复用的方式加载列表数据，根据数据源组数个数进行回调。支持上拉加载更多，下拉刷新数据。在上拉加载更多数据时，建议必要使用reloadData进行数据刷新，要采用局部刷新的方式进行刷新，效率会更高。
<br>⚠️  当cell的样式一致时，使用默认初始化方法即可，当cell样式较多时，要采用复用ID的形式进行初始化和赋值操作。下拉刷新和上拉加载功能两端需要做桥接[RefreshHandler](../docs/iOS_ScrollView_RefreshHandler桥接步骤)，另外，iOS默认展示滚动指示条，android默认不展示

# 构造方法
 [TableView](https://github.com/momotech/MLN/wiki/TableView-self-TableView-boolean-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) refreshEnable, [boolean](https://github.com/momotech/MLN/wiki/boolean) loadEnable)
 构造方法
<br>⚠️  刷新功能需桥接对应的代理方法

# API
#### [adapter](https://github.com/momotech/MLN/wiki/TableView-self-adapter-TableViewAdapter)([TableViewAdapter](https://github.com/momotech/MLN/wiki/TableViewAdapter) adapter)
 提供数据与view的绑定；提供点击等事件的回调
<br>⚠️  建议TableViewAdapter初始化完后再对TableView进行设置,因为设置adapter会触发刷新，当初始化完毕后设置可以减少刷新次数

#### [adapter](https://github.com/momotech/MLN/wiki/TableView-TableViewAdapter-adapter)()
 获取当前tableView绑定的adapter

#### [loadThreshold](https://github.com/momotech/MLN/wiki/TableView-self-loadThreshold-number)(number threshold)
 设置加载更多的阈值，默认为0，取值范围0~1
<br>⚠️  eg：0.5表示还剩一半屏幕高度的页面还未显示时，就触发setLoadingCallback回调

#### [loadThreshold](https://github.com/momotech/MLN/wiki/TableView-number-loadThreshold)()
 获取当前预加载的阈值

#### [contentOffset](https://github.com/momotech/MLN/wiki/TableView-self-contentOffset-Point)([Point](https://github.com/momotech/MLN/wiki/Point) a)
 设置内容偏移量
<br>⚠️  contentOffset，即内容偏移量，我们把tableView内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [contentOffset](https://github.com/momotech/MLN/wiki/TableView-Point-contentOffset)()
 获取内容偏移量坐标
<br>⚠️  contentOffset，即内容偏移量，我们把tableView内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [setScrollBeginCallback](https://github.com/momotech/MLN/wiki/TableView-self-setScrollBeginCallback-function)(function callback)
 设置开始滚动的回调

#### [setScrollingCallback](https://github.com/momotech/MLN/wiki/TableView-self-setScrollingCallback-function)(function callback)
 设置滚动中的回调

#### [setEndDraggingCallback](https://github.com/momotech/MLN/wiki/TableView-self-setEndDraggingCallback-function)(function callback)
 设置拖拽结束后的回调

#### [setStartDeceleratingCallback](https://github.com/momotech/MLN/wiki/TableView-self-setStartDeceleratingCallback-function)(function callback)
 设置开始减速滚动回调

#### [showScrollIndicator](https://github.com/momotech/MLN/wiki/TableView-self-showScrollIndicator-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) show)
 设置是否展示滚动指示器
<br>⚠️  Android部分场景，指示器位置不能划到底部

#### [reloadData](https://github.com/momotech/MLN/wiki/TableView-self-reloadData)()
 重新回调所有的cell高度，并回调当前屏幕上cell的init和filData方法
<br>⚠️  在数据量特别大的情况下，当数据量较大并且使用heightForCell回调高度时，注意涉及到需要计算的高度要使用lua table进行缓存

#### [reloadAtRow](https://github.com/momotech/MLN/wiki/TableView-self-reloadAtRow-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 刷新某一行的数据
<br>⚠️  动画效果仅ios有效，并且使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个

#### [reloadAtSection](https://github.com/momotech/MLN/wiki/TableView-self-reloadAtSection-number-boolean)(number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 刷新某个组里所有行的数据
<br>⚠️  动画效果仅ios有效，并且使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个

#### [scrollToTop](https://github.com/momotech/MLN/wiki/TableView-self-scrollToTop-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 滚动到控件的顶部

#### [scrollToCell](https://github.com/momotech/MLN/wiki/TableView-self-scrollToCell-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 滚动到某个cell

#### [deleteCellAtRow](https://github.com/momotech/MLN/wiki/TableView-self-deleteCellAtRow-number-number)(number row, number section)
 删除某行cell

#### [insertCellAtRow](https://github.com/momotech/MLN/wiki/TableView-self-insertCellAtRow-number-number)(number row, number section)
 在指定位置插入cell

#### [deleteCellsAtSection](https://github.com/momotech/MLN/wiki/TableView-self-deleteCellsAtSection-number-number-number)(number section, number startRow, number endRow)
 删除指定位置的cell

#### [insertCellsAtSection](https://github.com/momotech/MLN/wiki/TableView-self-insertCellsAtSection-number-number-number)(number section, number startRow, number endRow)
 在指定位置插入cell

#### [insertRow](https://github.com/momotech/MLN/wiki/TableView-self-insertRow-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 在指定位置插入cell

#### [deleteRow](https://github.com/momotech/MLN/wiki/TableView-self-deleteRow-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 删除指定位置的cell

#### [insertRowsAtSection](https://github.com/momotech/MLN/wiki/TableView-self-insertRowsAtSection-number-number-number-boolean)(number section, number startRow, number endRow, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 在指定位置范围插入cell

#### [deleteRowsAtSection](https://github.com/momotech/MLN/wiki/TableView-self-deleteRowsAtSection-number-number-number-boolean)(number section, number startRow, number endRow, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 在指定位置范围删除cell

#### [isStartPosition](https://github.com/momotech/MLN/wiki/TableView-boolean-isStartPosition)()
 是否在最顶端

#### [refreshEnable](https://github.com/momotech/MLN/wiki/TableView-self-refreshEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)
 设置是否开启下拉刷新功能
<br>⚠️  需要确保对应刷新的handler已经添加,在刷新过程中关闭会导致视图抖动

#### [refreshEnable](https://github.com/momotech/MLN/wiki/TableView-boolean-refreshEnable)()
 获取是否开启了下拉刷新功能，默认false

#### [isRefreshing](https://github.com/momotech/MLN/wiki/TableView-boolean-isRefreshing)()
 获取当前是否正在刷新中

#### [startRefreshing](https://github.com/momotech/MLN/wiki/TableView-self-startRefreshing)()
 开始刷新动作

#### [stopRefreshing](https://github.com/momotech/MLN/wiki/TableView-self-stopRefreshing)()
 停止刷新动作

#### [setRefreshingCallback](https://github.com/momotech/MLN/wiki/TableView-self-setRefreshingCallback-function)(function callback)
 设置触发了下拉刷新的回调

#### [loadEnable](https://github.com/momotech/MLN/wiki/TableView-self-loadEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) a)
 设置是否开启上拉加载更多
<br>⚠️  默认false，需要增加刷新对应的handler处理,在加载过程中关闭会导致视图抖动

#### [loadEnable](https://github.com/momotech/MLN/wiki/TableView-boolean-loadEnable)()
 获取当前是否开启了上拉加载更多功能

#### [isLoading](https://github.com/momotech/MLN/wiki/TableView-boolean-isLoading)()
 获取是否正在上拉加载中

#### [stopLoading](https://github.com/momotech/MLN/wiki/TableView-self-stopLoading)()
 停止加载更多的动作

#### [noMoreData](https://github.com/momotech/MLN/wiki/TableView-self-noMoreData)()
 触发没有更多数据，在TableView的底部会展示没有更多数据的提示

#### [resetLoading](https://github.com/momotech/MLN/wiki/TableView-self-resetLoading)()
 去除“没有更多数据”的状态，将状态变成普通状态

#### [loadError](https://github.com/momotech/MLN/wiki/TableView-self-loadError)()
 触发加载失败

#### [setOffsetWithAnim](https://github.com/momotech/MLN/wiki/TableView-self-setOffsetWithAnim-Point)([Point](https://github.com/momotech/MLN/wiki/Point) a)
 滚动到指定位置
<br>⚠️  iOS可用, android sdk version >= 1.5.0可用

#### [setLoadingCallback](https://github.com/momotech/MLN/wiki/TableView-self-setLoadingCallback-function)(function callback)
 设置触发了加载更多的回调

#### [cellWithSectionRow](https://github.com/momotech/MLN/wiki/TableView-table-cellWithSectionRow-number-number)(number section, number row)
 返回指定位置的cell, 只对屏幕内cell有效

#### [visibleCells](https://github.com/momotech/MLN/wiki/TableView-Array-visibleCells)()
 返回当前屏幕展示的所有cell

#### [setScrollEnable](https://github.com/momotech/MLN/wiki/TableView-self-setScrollEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)
 设置是否可以滚动

#### [i_bounces](https://github.com/momotech/MLN/wiki/TableView-self-i_bounces-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) bounces)
 设置是否开启弹性效果
<br>⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounces](https://github.com/momotech/MLN/wiki/TableView-boolean-i_bounces)()
 获取是否开启弹性效果
<br>⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/TableView-self-i_bounceVertical-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) bounces)
 设置是否开启垂直弹性效果
<br>⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/TableView-boolean-i_bounceVertical)()
 获取是否开启垂直弹性效果
<br>⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

