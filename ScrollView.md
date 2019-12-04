# 继承关系 
> [ScrollView](https://github.com/momotech/MLN/wiki/ScrollView) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
可滚动的view，没有复用


# 构造方法
 [ScrollView()](https://github.com/momotech/MLN/wiki/ScrollView-ScrollView-ScrollView)
 无参构造方法

 [ScrollView([boolean](https://github.com/momotech/MLN/wiki/boolean) a)](https://github.com/momotech/MLN/wiki/ScrollView-ScrollView-ScrollView-boolean)
 1个参数构造方法

 [ScrollView([boolean](https://github.com/momotech/MLN/wiki/boolean) a, [boolean](https://github.com/momotech/MLN/wiki/boolean) b)](https://github.com/momotech/MLN/wiki/ScrollView-ScrollView-ScrollView-boolean-boolean)
 2个参数构造方法

# API
#### ~~contentSize(Size a)~~ [❌](https://github.com/momotech/MLN/wiki/ScrollView-self-contentSize-Size)
 设置contentSize
⚠️  该方法已经弃用

#### [contentSize()](https://github.com/momotech/MLN/wiki/ScrollView-Size-contentSize)
 获取scrollView可滚动区域尺寸

#### [contentOffset([Point](https://github.com/momotech/MLN/wiki/Point) a)](https://github.com/momotech/MLN/wiki/ScrollView-self-contentOffset-Point)
 设置内容偏移量
⚠️  contentOffset，即内容偏移量，我们把scrollView内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [contentOffset()](https://github.com/momotech/MLN/wiki/ScrollView-Point-contentOffset)
 获取内容偏移量坐标
⚠️  contentOffset，即内容偏移量，我们把scrollView内容的左上角坐标看做原点origin(0, 0),内容偏移量即为当前实现内容的左上角坐标pt与origin之间的差值contentOffset(pt.x - origin.x, pt.y - origin.y)

#### [showsHorizontalScrollIndicator([boolean](https://github.com/momotech/MLN/wiki/boolean) a)](https://github.com/momotech/MLN/wiki/ScrollView-self-showsHorizontalScrollIndicator-boolean)
 设置是否显示水平滚动指示器

#### [showsHorizontalScrollIndicator()](https://github.com/momotech/MLN/wiki/ScrollView-boolean-showsHorizontalScrollIndicator)
 获取是否显示水平滚动指示器状态

#### [showsVerticalScrollIndicator([boolean](https://github.com/momotech/MLN/wiki/boolean) a)](https://github.com/momotech/MLN/wiki/ScrollView-self-showsVerticalScrollIndicator-boolean)
 设置是否显示竖直滚动指示器

#### [showsVerticalScrollIndicator()](https://github.com/momotech/MLN/wiki/ScrollView-boolean-showsVerticalScrollIndicator)
 获取是否显示竖直滚动指示器

#### [setScrollBeginCallback(function a)](https://github.com/momotech/MLN/wiki/ScrollView-self-setScrollBeginCallback-function)
 设置开始滚动回调

#### [setScrollingCallback(function a)](https://github.com/momotech/MLN/wiki/ScrollView-self-setScrollingCallback-function)
 设置滚动中回调

#### [setEndDraggingCallback(function a)](https://github.com/momotech/MLN/wiki/ScrollView-self-setEndDraggingCallback-function)
 设置拖拽结束回调，即拖动结束手指离开屏幕的瞬间

#### [setStartDeceleratingCallback(function a)](https://github.com/momotech/MLN/wiki/ScrollView-self-setStartDeceleratingCallback-function)
 设置滚动开始减速的回调

#### [setScrollEndCallback(function a)](https://github.com/momotech/MLN/wiki/ScrollView-self-setScrollEndCallback-function)
 设置滚动结束回调

#### [setContentInset(number a, number b, number c, number d)](https://github.com/momotech/MLN/wiki/ScrollView-self-setContentInset-number-number-number-number)
 设置内边距
⚠️  iOS 有效，安卓空实现

#### [getContentInset(function a)](https://github.com/momotech/MLN/wiki/ScrollView-self-getContentInset-function)
 获取内边距回调

#### ~~setScrollIndicatorInset(number a, number b, number c, number d)~~ [❌](https://github.com/momotech/MLN/wiki/ScrollView-self-setScrollIndicatorInset-number-number-number-number)
 设置滚动指示器边距，当有需求处理指示器的上下左右边偏移量时使用
⚠️  iOS 有效，安卓空实现

#### [setOffsetWithAnim([Point](https://github.com/momotech/MLN/wiki/Point) a)](https://github.com/momotech/MLN/wiki/ScrollView-self-setOffsetWithAnim-Point)
 滚动到指定位置

#### [setScrollEnable([boolean](https://github.com/momotech/MLN/wiki/boolean) a)](https://github.com/momotech/MLN/wiki/ScrollView-self-setScrollEnable-boolean)
 设置是否可以滚动

#### [i_bounces([boolean](https://github.com/momotech/MLN/wiki/boolean) bounces)](https://github.com/momotech/MLN/wiki/ScrollView-self-i_bounces-boolean)
 设置是否开启弹性效果
⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounces()](https://github.com/momotech/MLN/wiki/ScrollView-boolean-i_bounces)
 获取是否开启弹性效果
⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceHorizontal([boolean](https://github.com/momotech/MLN/wiki/boolean) bounces)](https://github.com/momotech/MLN/wiki/ScrollView-self-i_bounceHorizontal-boolean)
 设置是否开启横向弹性效果
⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceHorizontal()](https://github.com/momotech/MLN/wiki/ScrollView-boolean-i_bounceHorizontal)
 获取是否开启横向弹性效果
⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical([boolean](https://github.com/momotech/MLN/wiki/boolean) bounces)](https://github.com/momotech/MLN/wiki/ScrollView-self-i_bounceVertical-boolean)
 设置是否开启垂直弹性效果
⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [i_bounceVertical()](https://github.com/momotech/MLN/wiki/ScrollView-boolean-i_bounceVertical)
 获取是否开启垂直弹性效果
⚠️  iOS私有方法，仅在必要时使用，使用时需判断平台

#### [a_flingSpeed([float](https://github.com/momotech/MLN/wiki/float) speed)](https://github.com/momotech/MLN/wiki/ScrollView-float-a_flingSpeed-float)
 设置滚动速度
⚠️  Android私有方法
@version  sdk1.5.0

