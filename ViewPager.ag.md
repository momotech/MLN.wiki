[点击查看ViewPager的Demo](https://github.com/momotech/MLN/wiki/ViewPagerDemo.ag)
# 继承关系 
> [ViewPager](https://github.com/momotech/MLN/wiki/ViewPager.ag) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View.ag) 

# 简介
一个可自动滚动可翻页的控件

该控件提供切换页面等功能，更可以同TabSegment控件进行联动，开发出复杂的联动效果

# 构造方法
 [ViewPager](https://github.com/momotech/MLN/wiki/ViewPager-ViewPager-ViewPager)()
 构造方法

 [ViewPager](https://github.com/momotech/MLN/wiki/ViewPager-self-ViewPager-table)([table](https://github.com/momotech/MLN/wiki/table.ag) sourceData)
 构造方法

# API
#### [ID](https://github.com/momotech/MLN/wiki/ViewPager-self-ID-string)(string id)
 设置视图id

#### [bind](https://github.com/momotech/MLN/wiki/ViewPager-self-bind-function)(function func)
 绑定函数

#### [bindData](https://github.com/momotech/MLN/wiki/ViewPager-self-bindData-table)([table](https://github.com/momotech/MLN/wiki/table.ag) sourceData)
 绑定数据

#### [bindCell](https://github.com/momotech/MLN/wiki/ViewPager-self-bindCell-function)(function func)
 绑定cell

#### [getCurrentPage](https://github.com/momotech/MLN/wiki/ViewPager-self-getCurrentPage)()
 获取ViewPager当前页的页数

#### [onSelected](https://github.com/momotech/MLN/wiki/ViewPager-self-onSelected-function)(function func)
 滚动停止状态，页面选中回调

#### [onChangeSelected](https://github.com/momotech/MLN/wiki/ViewPager-self-onChangeSelected-function)(function func)
 滑动后选中具体页面位置回调 (如果还是在当前Page页面，则不会回调，只有页面position发生变化后才会回调)

#### [scrollToPage](https://github.com/momotech/MLN/wiki/ViewPager-self-scrollToPage-number)(number index)
 滚动到具体页

#### [setScrollEnable](https://github.com/momotech/MLN/wiki/ViewPager-self-setScrollEnable-boolean)([boolean](https://github.com/momotech/MLN/wiki/boolean.ag) enable)
 设置是否可以滚动

#### [setTabScrollingListener](https://github.com/momotech/MLN/wiki/ViewPager-self-setTabScrollingListener-function)(function func)
 设置滚动百分比回调

#### [spacing](https://github.com/momotech/MLN/wiki/ViewPager-self-spacing-number)(number spacing)
 设置每一页之间的距离

#### [setPageClickListener](https://github.com/momotech/MLN/wiki/ViewPager-self-setPageClickListener-function)(function func)
 设置点击了某一页的回调

