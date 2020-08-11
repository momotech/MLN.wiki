[点击查看TabSegment的Demo](https://github.com/momotech/MLN/wiki/TabSegmentDemo.llua)
# 继承关系 
> [TabSegment](https://github.com/momotech/MLN/wiki/TabSegment) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
标签切换控件


# 构造方法
 [TabSegment](https://github.com/momotech/MLN/wiki/TabSegment-self-TabSegment-table-table-View)([table](https://github.com/momotech/MLN/wiki/table) texts, [table](https://github.com/momotech/MLN/wiki/table) items, [View](https://github.com/momotech/MLN/wiki/View) progressbar)
 构造方法

# API
#### [setAnimation](https://github.com/momotech/MLN/wiki/TabSegment-self-setAnimation-AnimProperty-table-table)([AnimProperty](https://github.com/momotech/MLN/wiki/AnimProperty) animType, [table](https://github.com/momotech/MLN/wiki/table) fromValue, [table](https://github.com/momotech/MLN/wiki/table) toValue)
 设置当前的页数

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

