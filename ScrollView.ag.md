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
#### [ID](https://github.com/momotech/MLN/wiki/ScrollView-self-ID-string)(string id)
 设置视图id

#### [bind](https://github.com/momotech/MLN/wiki/ScrollView-self-bind-function)(function func)
 绑定函数

#### ~~contentSize(Size size)~~ [❌](https://github.com/momotech/MLN/wiki/ScrollView-self-contentSize-Size)
 设置contentSize

⚠️  该方法已经弃用

#### [contentSize](https://github.com/momotech/MLN/wiki/ScrollView-Size-contentSize)()
 获取scrollView可滚动区域尺寸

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

#### [scrollBegin](https://github.com/momotech/MLN/wiki/ScrollView-self-scrollBegin-function)(function callback)
 设置开始滚动回调

#### [scrolling](https://github.com/momotech/MLN/wiki/ScrollView-self-scrolling-function)(function callback)
 设置滚动中回调

#### [endDragging](https://github.com/momotech/MLN/wiki/ScrollView-self-endDragging-function)(function callback)
 设置拖拽结束回调，即拖动结束手指离开屏幕的瞬间

#### [startDecelerating](https://github.com/momotech/MLN/wiki/ScrollView-self-startDecelerating-function)(function callback)
 设置滚动开始减速的回调

#### [scrollEnd](https://github.com/momotech/MLN/wiki/ScrollView-self-scrollEnd-function)(function callback)
 设置滚动结束回调

#### [setContentInset](https://github.com/momotech/MLN/wiki/ScrollView-self-setContentInset-number-number-number-number)(number top, number right, number bottom, number left)
 设置内边距

⚠️  iOS 有效，安卓空实现

#### [getContentInset](https://github.com/momotech/MLN/wiki/ScrollView-self-getContentInset-function)(function callback)
 获取内边距回调

#### ~~setScrollIndicatorInset(number top, number right, number bottom, number left)~~ [❌](https://github.com/momotech/MLN/wiki/ScrollView-self-setScrollIndicatorInset-number-number-number-number)
 设置滚动指示器边距，当有需求处理指示器的上下左右边偏移量时使用

⚠️  iOS 有效，安卓空实现

#### [setOffsetWithAnim](https://github.com/momotech/MLN/wiki/ScrollView-self-setOffsetWithAnim-Point)([Point](https://github.com/momotech/MLN/wiki/Point.ag) offset)
 滚动到指定位置

#### [setScrollEnable](https://github.com/momotech/MLN/wiki/ScrollView-self-setScrollEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) canScroll)
 设置是否可以滚动

#### [i_bounces](https://github.com/momotech/MLN/wiki/ScrollView-self-i_bounces-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) bounces)
 设置是否开启弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounces](https://github.com/momotech/MLN/wiki/ScrollView-boolean-i_bounces)()
 获取是否开启弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceHorizontal](https://github.com/momotech/MLN/wiki/ScrollView-self-i_bounceHorizontal-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) bounces)
 设置是否开启横向弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceHorizontal](https://github.com/momotech/MLN/wiki/ScrollView-boolean-i_bounceHorizontal)()
 获取是否开启横向弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/ScrollView-self-i_bounceVertical-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) bounces)
 设置是否开启垂直弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical](https://github.com/momotech/MLN/wiki/ScrollView-boolean-i_bounceVertical)()
 获取是否开启垂直弹性效果

⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [a_flingSpeed](https://github.com/momotech/MLN/wiki/ScrollView-float-a_flingSpeed-float)([float](https://github.com/momotech/MLN/wiki/float.ag) speed)
 设置滚动速度

⚠️  Android私有方法

