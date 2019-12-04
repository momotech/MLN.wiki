# 继承关系 
> [ViewPager](https://github.com/momotech/MLN/wiki/ViewPager) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
一个可自动滚动可翻页的控件

该控件提供了无限滚动，自动滚动，手动切换页面等功能，更可以同TabSegment控件进行联动，开发出复杂的联动效果

# 构造方法
 [ViewPager()](https://github.com/momotech/MLN/wiki/ViewPager-ViewPager-ViewPager)
 构造方法

# API
#### [adapter([ViewPagerAdapter](https://github.com/momotech/MLN/wiki/ViewPagerAdapter) a)](https://github.com/momotech/MLN/wiki/ViewPager-self-adapter-ViewPagerAdapter)
 设置数据和事件的适配器
⚠️  鉴于设置adapter时会触发刷新，尽量初始化完毕后再进行设置

#### [adapter()](https://github.com/momotech/MLN/wiki/ViewPager-ViewPagerAdapter-adapter)
 获取当前控件所绑定的适配器

#### [autoScroll([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)](https://github.com/momotech/MLN/wiki/ViewPager-self-autoScroll-boolean)
 控制是否开启自动滚动

#### [autoScroll()](https://github.com/momotech/MLN/wiki/ViewPager-boolean-autoScroll)
 获取当前设置的自动滚动状态

#### [recurrence([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)](https://github.com/momotech/MLN/wiki/ViewPager-self-recurrence-boolean)
 设置是否循环滚动，默认为false
⚠️  绑定了[TabSegmentView](TabSegmentView.html)后不可用。状态修改后，一定要reloadData

#### [recurrence()](https://github.com/momotech/MLN/wiki/ViewPager-boolean-recurrence)
 获取当前循环滚动状态

#### [frameInterval(number time)](https://github.com/momotech/MLN/wiki/ViewPager-self-frameInterval-number)
 设置自动滚动的时间间隔，默认为2s

#### [frameInterval()](https://github.com/momotech/MLN/wiki/ViewPager-number-frameInterval)
 获取自动滚动的时间间隔

#### [showIndicator([boolean](https://github.com/momotech/MLN/wiki/boolean) show)](https://github.com/momotech/MLN/wiki/ViewPager-self-showIndicator-boolean)
 控制是否展示指示器

#### [showIndicator()](https://github.com/momotech/MLN/wiki/ViewPager-boolean-showIndicator)
 获取指示器的状态

#### [aheadLoad([boolean](https://github.com/momotech/MLN/wiki/boolean) open)](https://github.com/momotech/MLN/wiki/ViewPager-self-aheadLoad-boolean)
 控制是否开启预加载

#### [aheadLoad()](https://github.com/momotech/MLN/wiki/ViewPager-boolean-aheadLoad)
 获取是否开启预加载

#### ~~endDragging(function callback)~~ [❌](https://github.com/momotech/MLN/wiki/ViewPager-self-endDragging-function)
 page页结束滚动时回调
⚠️  索引从1开始

#### [onChangeSelected(function callback)](https://github.com/momotech/MLN/wiki/ViewPager-self-onChangeSelected-function)
 滑动后选中具体页面位置回调
⚠️  如果还是在当前Page页面，则不会回调，只有页面position发生变化后才会回调
@version  sdk1.5.0

#### [reloadData()](https://github.com/momotech/MLN/wiki/ViewPager-self-reloadData)
 刷新所有的数据

#### [scrollToPage(number position, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)](https://github.com/momotech/MLN/wiki/ViewPager-self-scrollToPage-number-boolean)
 滚动到某页

#### [currentPageColor([Color](https://github.com/momotech/MLN/wiki/Color) color)](https://github.com/momotech/MLN/wiki/ViewPager-self-currentPageColor-Color)
 设置指示器当前帧的颜色

#### [pageDotColor([Color](https://github.com/momotech/MLN/wiki/Color) color)](https://github.com/momotech/MLN/wiki/ViewPager-self-pageDotColor-Color)
 设置指示器默认点的颜色

#### [currentPage()](https://github.com/momotech/MLN/wiki/ViewPager-number-currentPage)
 获取ViewPager当前页的页数

#### [setPreRenderCount(number count)](https://github.com/momotech/MLN/wiki/ViewPager-self-setPreRenderCount-number)
 设置预加载页面数量
⚠️  Android专用

#### [cellWillAppear(function callback)](https://github.com/momotech/MLN/wiki/ViewPager-self-cellWillAppear-function)
 设置cell将要显示回调

#### [cellDidDisappear(function callback)](https://github.com/momotech/MLN/wiki/ViewPager-self-cellDidDisappear-function)
 设置cell已经消失的回调

#### [setPageClickListener(function callback)](https://github.com/momotech/MLN/wiki/ViewPager-self-setPageClickListener-function)
 设置点击了某一页的回调

#### [setScrollEnable([boolean](https://github.com/momotech/MLN/wiki/boolean) enable)](https://github.com/momotech/MLN/wiki/ViewPager-self-setScrollEnable-boolean)
 设置是否开可滚动

#### [setTabScrollingListener(function callback)](https://github.com/momotech/MLN/wiki/ViewPager-self-setTabScrollingListener-function)
 设置滚动百分比回调
@version  sdk1.5.0

