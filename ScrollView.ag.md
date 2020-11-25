[点击查看ScrollView的Demo](https://github.com/momotech/MLN/wiki/ScrollViewDemo.ag)
# 继承关系 
> [ScrollView](https://github.com/momotech/MLN/wiki/ScrollView.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
可滚动的view，没有复用


# 构造方法
 [ScrollView](https://github.com/momotech/MLN/wiki/ScrollView-ScrollView-ScrollView)()
 无参构造方法

 [ScrollView](https://github.com/momotech/MLN/wiki/ScrollView-ScrollView-ScrollView-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isHorizontal)
 1个参数构造方法

 [ScrollView](https://github.com/momotech/MLN/wiki/ScrollView-ScrollView-ScrollView-boolean-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isHorizontal, [boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isLinear)
 2个参数构造方法

# API
#### [contentOffset](https://github.com/momotech/MLN/wiki/ScrollView-self-contentOffset-Point)([Point](https://github.com/momotech/MLN/wiki/Point.ag) offset)
 设置内容偏移量

⚠️  contentOffset，即内容偏移量，我们把scrollView内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [contentOffset](https://github.com/momotech/MLN/wiki/ScrollView-Point-contentOffset)()
 获取内容偏移量坐标

⚠️  contentOffset，即内容偏移量，我们把scrollView内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [showsHorizontalScrollIndicator](https://github.com/momotech/MLN/wiki/ScrollView-self-showsHorizontalScrollIndicator-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isShow)
 设置是否显示水平滚动指示器

#### [showsHorizontalScrollIndicator](https://github.com/momotech/MLN/wiki/ScrollView-boolean-showsHorizontalScrollIndicator)()
 获取是否显示水平滚动指示器状态

#### [showsVerticalScrollIndicator](https://github.com/momotech/MLN/wiki/ScrollView-self-showsVerticalScrollIndicator-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) isShow)
 设置是否显示竖直滚动指示器

#### [showsVerticalScrollIndicator](https://github.com/momotech/MLN/wiki/ScrollView-boolean-showsVerticalScrollIndicator)()
 获取是否显示竖直滚动指示器

#### [setScrollEnable](https://github.com/momotech/MLN/wiki/ScrollView-self-setScrollEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) canScroll)
 设置是否可以滚动

#### [scrollBegin](https://github.com/momotech/MLN/wiki/ScrollView-self-scrollBegin-function)(function callback)
 设置开始滚动回调

#### [scrolling](https://github.com/momotech/MLN/wiki/ScrollView-self-scrolling-function)(function callback)
 设置滚动中回调

#### [scrollEnd](https://github.com/momotech/MLN/wiki/ScrollView-self-scrollEnd-function)(function callback)
 设置滚动结束回调

#### [endDragging](https://github.com/momotech/MLN/wiki/ScrollView-self-endDragging-function)(function callback)
 设置拖拽结束回调，即拖动结束手指离开屏幕的瞬间

#### [startDecelerating](https://github.com/momotech/MLN/wiki/ScrollView-self-startDecelerating-function)(function callback)
 设置滚动开始减速的回调

#### [setOffsetWithAnim](https://github.com/momotech/MLN/wiki/ScrollView-self-setOffsetWithAnim-Point)([Point](https://github.com/momotech/MLN/wiki/Point.ag) offset)
 滚动到指定位置

#### [subs](https://github.com/momotech/MLN/wiki/ScrollView-self-subs-View)([View](https://github.com/momotech/MLN/wiki/View.ag) subview)
 添加多个子视图

#### [addView](https://github.com/momotech/MLN/wiki/ScrollView-self-addView-View)([View](https://github.com/momotech/MLN/wiki/View.ag) subView)
 添加一个子视图

#### [insertView](https://github.com/momotech/MLN/wiki/ScrollView-self-insertView-View-number)([View](https://github.com/momotech/MLN/wiki/View.ag) subView, number idx)
 将视图插入到当前视图的某一个层级

#### [removeAllSubviews](https://github.com/momotech/MLN/wiki/ScrollView-self-removeAllSubviews)()
 移除当前视图所有的子视图

