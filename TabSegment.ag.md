[点击查看TabSegment的Demo](https://github.com/momotech/MLN/wiki/TabSegmentDemo.ag)
# 继承关系 
> [TabSegment](https://github.com/momotech/MLN/wiki/TabSegment.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
标签切换控件


# 构造方法
 [TabSegment](https://github.com/momotech/MLN/wiki/TabSegment-self-TabSegment-table)([table](https://github.com/momotech/MLN/wiki/table.ag) datas)
 构造方法

# API
#### [setupProgressBar](https://github.com/momotech/MLN/wiki/TabSegment-self-setupProgressBar-function)(function func)
 function类型，在回调中自定义进度条

#### [animationType](https://github.com/momotech/MLN/wiki/TabSegment-self-animationType-AnimProperty)([AnimProperty](https://github.com/momotech/MLN/wiki/AnimProperty.ag) type)
 自定义tab动画类型

⚠️  如果要自定义动画必须调用该方法，以及from和to方法

#### [from](https://github.com/momotech/MLN/wiki/TabSegment-self-from-table)([table](https://github.com/momotech/MLN/wiki/table.ag) fromValue)
 自定义tab动画的起始状态

#### [to](https://github.com/momotech/MLN/wiki/TabSegment-self-to-table)([table](https://github.com/momotech/MLN/wiki/table.ag) toValue)
 自定义tab动画的终止状态

#### [bindData](https://github.com/momotech/MLN/wiki/TabSegment-self-bindData-type)([type](https://github.com/momotech/MLN/wiki/type.ag) type)
 绑定数据源

#### [bindCell](https://github.com/momotech/MLN/wiki/TabSegment-self-bindCell-function)(function func)
 绑定cell

#### [setCurrentIndex](https://github.com/momotech/MLN/wiki/TabSegment-self-setCurrentIndex-number)(number index)
 设置tabSegment当前选中下标

#### [getCurrentIndex](https://github.com/momotech/MLN/wiki/TabSegment-self-getCurrentIndex)()
 获取tabSegment当前选中下标

#### [onSelected](https://github.com/momotech/MLN/wiki/TabSegment-self-onSelected-function)(function func)
 点击tabSegment的回调，回调中的参数index为选中的下标

#### [scroll](https://github.com/momotech/MLN/wiki/TabSegment-self-scroll-number-number-number)(number fromIndex, number toIndex, number progress)
 配合viewPager等使用时需要调用，实现联动效果

#### [bindViewPager](https://github.com/momotech/MLN/wiki/TabSegment-self-bindViewPager-string)(string vpid)
 绑定ViewPager

