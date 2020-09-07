[点击查看CollectionView的Demo](https://github.com/momotech/MLN/wiki/CollectionViewDemo.lua)
# 继承关系 
> [CollectionView](https://github.com/momotech/MLN/wiki/CollectionView) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
CollectionView, 提供列表功能组件，支持水平、竖直方向滚动，非常适合长列表的展示


⚠️  iOS默认展示滚动指示条，android默认不展示

# 构造方法
 [CollectionView](https://github.com/momotech/MLN/wiki/CollectionView-CollectionView-CollectionView-boolean-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) refreshEnable, [boolean](https://github.com/momotech/MLN/wiki/boolean) loadEnable)
 构造方法

# API
#### [adapter](https://github.com/momotech/MLN/wiki/CollectionView-self-adapter-CollectionViewAdapter)([CollectionViewAdapter](https://github.com/momotech/MLN/wiki/CollectionViewAdapter) adapter)
 设置adapter

#### [adapter](https://github.com/momotech/MLN/wiki/CollectionView-CollectionViewAdapter-adapter)()
 获取当前CollectionView绑定的adapter

#### [layout](https://github.com/momotech/MLN/wiki/CollectionView-self-layout-CollectionViewLayout)([CollectionViewLayout](https://github.com/momotech/MLN/wiki/CollectionViewLayout) layout)
 设置layout

#### [layout](https://github.com/momotech/MLN/wiki/CollectionView-CollectionViewLayout-layout)()
 获取和CollectionView绑定的layout

⚠️  建议使用CollectionViewLayout

#### [openReuseCell](https://github.com/momotech/MLN/wiki/CollectionView-self-openReuseCell-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) openReuseCell)
 设置是否打开多虚拟机cell重用

⚠️  预留，不建议使用此方法

#### [openReuseCell](https://github.com/momotech/MLN/wiki/CollectionView-boolean-openReuseCell)()
 获取是否打开多虚拟机cell重用

⚠️  预留，不建议使用此方法

#### [scrollDirection](https://github.com/momotech/MLN/wiki/CollectionView-self-scrollDirection-ScrollDirection)([ScrollDirection](https://github.com/momotech/MLN/wiki/ScrollDirection) direction)
 设置滚动方向

#### [scrollDirection](https://github.com/momotech/MLN/wiki/CollectionView-ScrollDirection-scrollDirection)()
 获取滚动方向

⚠️  支持横向ScrollDirection.HORIZONTAL、纵向ScrollDirection.VERTICAL

#### [showScrollIndicator](https://github.com/momotech/MLN/wiki/CollectionView-self-showScrollIndicator-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) showIndicator)
 设置是否显示滚动指示器

#### [showScrollIndicator](https://github.com/momotech/MLN/wiki/CollectionView-boolean-showScrollIndicator)()
 获取是否显示滚动器状态

#### [loadThreshold](https://github.com/momotech/MLN/wiki/CollectionView-self-loadThreshold-number)(number loadThreshold)
 设置回调加载更多方法的阈值

#### [loadThreshold](https://github.com/momotech/MLN/wiki/CollectionView-number-loadThreshold)()
 获取提前加载更多内容的阈值,取值范围0~无穷大, 默认0

#### [contentOffset](https://github.com/momotech/MLN/wiki/CollectionView-self-contentOffset-Point)([Point](https://github.com/momotech/MLN/wiki/Point) contentOffset)
 设置内容偏移量

⚠️  contentOffset，即内容偏移量，我们把tableView内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [contentOffset](https://github.com/momotech/MLN/wiki/CollectionView-Point-contentOffset)()
 获取内容偏移量坐标

⚠️  contentOffset，即内容偏移量，我们把tableView内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [setScrollBeginCallback](https://github.com/momotech/MLN/wiki/CollectionView-self-setScrollBeginCallback-function)(function scrollBeginCallback)
 设置开始滚动的回调

#### [setScrollingCallback](https://github.com/momotech/MLN/wiki/CollectionView-self-setScrollingCallback-function)(function scrollingCallback)
 设置滚动中的回调

#### [setEndDraggingCallback](https://github.com/momotech/MLN/wiki/CollectionView-self-setEndDraggingCallback-function)(function endDraggingCallback)
 设置停止拖拽的回调

#### [setStartDeceleratingCallback](https://github.com/momotech/MLN/wiki/CollectionView-self-setStartDeceleratingCallback-function)(function startDeceleratingCallback)
 设置开始减速滚动回调

#### [reloadData](https://github.com/momotech/MLN/wiki/CollectionView-self-reloadData)()
 刷新当前控件的所有数据

#### [reloadAtRow](https://github.com/momotech/MLN/wiki/CollectionView-self-reloadAtRow-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animate)
 重新加载指定cell

⚠️  动画效果仅ios有效，使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个

#### [reloadAtSection](https://github.com/momotech/MLN/wiki/CollectionView-self-reloadAtSection-number-boolean)(number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animate)
 重新渲染指定section的cell

⚠️  动画效果仅ios有效，使用时请勿改变其他cell的内容，否则两端会有差异：android可以更新多个cell，ios只能更新单个

#### [scrollToCell](https://github.com/momotech/MLN/wiki/CollectionView-self-scrollToCell-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animate)
 滚动到指定cell

#### [scrollToTop](https://github.com/momotech/MLN/wiki/CollectionView-self-scrollToTop-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) animate)
 滚动到列表顶部

#### [isStartPosition](https://github.com/momotech/MLN/wiki/CollectionView-boolean-isStartPosition)()
 是否在最顶端

#### [deleteCellAtRow](https://github.com/momotech/MLN/wiki/CollectionView-self-deleteCellAtRow-number-number)(number row, number section)
 删除指定位置的cell

⚠️  请勿改变多个cell，或其他cell数据，否则有差异

#### [insertCellAtRow](https://github.com/momotech/MLN/wiki/CollectionView-self-insertCellAtRow-number-number)(number row, number section)
 在指定位置插入cell

⚠️  请勿改变多个cell，或其他cell数据，否则有差异，如果在屏幕外插入cell、可能会错位

#### [insertCellsAtSection](https://github.com/momotech/MLN/wiki/CollectionView-self-insertCellsAtSection-number-number-number)(number section, number startRow, number endRow)
 在指定位置插入cell

⚠️  请勿改变其他cell数据，或越界刷新，否则有差异

#### [deleteCellsAtSection](https://github.com/momotech/MLN/wiki/CollectionView-self-deleteCellsAtSection-number-number-number)(number section, number startRow, number endRow)
 删除指定位置cell

⚠️  请勿改变其他cell数据，或越界刷新，否则有差异

#### [pointAtIndexPath](https://github.com/momotech/MLN/wiki/CollectionView-Point-pointAtIndexPath-number-number)(number row, number section)
 获取指定section、row的cell的起始坐标，仅iOS存在此方法

⚠️  仅iOS存在此方法, 不建议使用

#### [deleteRow](https://github.com/momotech/MLN/wiki/CollectionView-self-deleteRow-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animate)
 删除指定位置的cell

⚠️  请勿改变多个cell，或其他cell数据，否则有差异

#### [insertRow](https://github.com/momotech/MLN/wiki/CollectionView-self-insertRow-number-number-boolean)(number row, number section, [boolean](https://github.com/momotech/MLN/wiki/boolean) animate)
 在指定位置插入cell

⚠️  请勿改变多个cell，或其他cell数据，否则有差异，如果在屏幕外插入cell、可能会错位

#### [insertRowsAtSection](https://github.com/momotech/MLN/wiki/CollectionView-self-insertRowsAtSection-number-number-number-boolean)(number section, number startRow, number endRow, [boolean](https://github.com/momotech/MLN/wiki/boolean) animate)
 在指定位置插入cell

⚠️  请勿改变其他section数据，或越界刷新，否则有差异

#### [deleteRowsAtSection](https://github.com/momotech/MLN/wiki/CollectionView-self-deleteRowsAtSection-number-number-number-boolean)(number section, number startRow, number endRow, [boolean](https://github.com/momotech/MLN/wiki/boolean) animate)
 删除指定位置cell

⚠️  请勿改变其他section数据，或越界刷新，否则有差异

#### [refreshEnable](https://github.com/momotech/MLN/wiki/CollectionView-self-refreshEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) refreshEnable)
 设置是否支持下拉刷新

⚠️  默认false，需要增加刷新对应的handler处理,在刷新过程中关闭会导致视图抖动

#### [refreshEnable](https://github.com/momotech/MLN/wiki/CollectionView-boolean-refreshEnable)()
 获取是否支持下拉刷新状态

#### [isRefreshing](https://github.com/momotech/MLN/wiki/CollectionView-boolean-isRefreshing)()
 是否正在下拉刷新

#### [startRefreshing](https://github.com/momotech/MLN/wiki/CollectionView-self-startRefreshing)()
 移动到列表开头，并开始下拉刷新

#### [stopRefreshing](https://github.com/momotech/MLN/wiki/CollectionView-self-stopRefreshing)()
 停止下拉刷新动画

#### [setRefreshingCallback](https://github.com/momotech/MLN/wiki/CollectionView-self-setRefreshingCallback-function)(function refreshingCallback)
 设置下拉刷新触发后的回调

#### [loadEnable](https://github.com/momotech/MLN/wiki/CollectionView-self-loadEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) loadEnable)
 设置是否支持加载更多

⚠️  默认false，需要增加刷新对应的handler处理,在加载过程中关闭会导致视图抖动

#### [loadEnable](https://github.com/momotech/MLN/wiki/CollectionView-boolean-loadEnable)()
 获取是否支持加载更多状态

#### [isLoading](https://github.com/momotech/MLN/wiki/CollectionView-boolean-isLoading)()
 是否正在上拉加载

#### [stopLoading](https://github.com/momotech/MLN/wiki/CollectionView-self-stopLoading)()
 停止上拉加载，停止转圈动画

#### [noMoreData](https://github.com/momotech/MLN/wiki/CollectionView-self-noMoreData)()
 没有更多数据，之后再上拉不会触发loading回调

#### [resetLoading](https://github.com/momotech/MLN/wiki/CollectionView-self-resetLoading)()
 去除“没有更多数据”的状态，将状态变成普通状态

#### [loadError](https://github.com/momotech/MLN/wiki/CollectionView-self-loadError)()
 显示加载错误，android有效，iOS空实现

#### [setLoadingCallback](https://github.com/momotech/MLN/wiki/CollectionView-self-setLoadingCallback-function)(function loadingCallback)
 设置上拉加载触发后的回调

#### [cellWithSectionRow](https://github.com/momotech/MLN/wiki/CollectionView-table-cellWithSectionRow-number-number)(number section, number row)
 返回指定位置的cell，只对屏幕内cell有效

#### [visibleCells](https://github.com/momotech/MLN/wiki/CollectionView-Array-visibleCells)()
 返回当前屏幕展示的所有cell

#### [setScrollEnable](https://github.com/momotech/MLN/wiki/CollectionView-self-setScrollEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)
 设置是否可以滚动

#### [setOffsetWithAnim](https://github.com/momotech/MLN/wiki/CollectionView-self-setOffsetWithAnim-Point)([Point](https://github.com/momotech/MLN/wiki/Point) point)
 滚动到指定位置

⚠️  iOS可用, android sdk version >= 1.5.0可用

#### [i_bounces](https://github.com/momotech/MLN/wiki/CollectionView-self-i_bounces-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) bounces)
 设置是否开启弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounces](https://github.com/momotech/MLN/wiki/CollectionView-boolean-i_bounces)()
 获取是否开启弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceHorizontal](https://github.com/momotech/MLN/wiki/CollectionView-self-i_bounceHorizontal-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) bounces)
 设置是否开启横向弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceHorizontal](https://github.com/momotech/MLN/wiki/CollectionView-boolean-i_bounceHorizontal)()
 获取是否开启横向弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/CollectionView-self-i_bounceVertical-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean) bounces)
 设置是否开启垂直弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/CollectionView-boolean-i_bounceVertical)()
 获取是否开启垂直弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

