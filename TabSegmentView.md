[点击查看TabSegmentView的Demo](https://github.com/momotech/MLN/wiki/TabSegmentViewDemo.lua)
# 继承关系 
> [TabSegmentView](https://github.com/momotech/MLN/wiki/TabSegmentView) <font color=#FF1493 >extends</font> [View](https://github.com/momotech/MLN/wiki/View) 

# 简介
标签切换控件


# 构造方法
 [TabSegmentView](https://github.com/momotech/MLN/wiki/TabSegmentView-self-TabSegmentView-Rect-Array-Color)([Rect](https://github.com/momotech/MLN/wiki/Rect) frame, [Array](https://github.com/momotech/MLN/wiki/Array) titles, [Color](https://github.com/momotech/MLN/wiki/Color) tintColor)
 构造方法

# API
#### [currentIndex](https://github.com/momotech/MLN/wiki/TabSegmentView-self-currentIndex-number)(number cIndex)
 设置当前的页数

#### [currentIndex](https://github.com/momotech/MLN/wiki/TabSegmentView-number-currentIndex)()
 获取当前的选中页

#### [normalFontSize](https://github.com/momotech/MLN/wiki/TabSegmentView-self-normalFontSize-number)(number fontSize)
 设置默认字体大小

#### [normalFontSize](https://github.com/momotech/MLN/wiki/TabSegmentView-number-normalFontSize)()
 获取默认字体大小

#### [selectScale](https://github.com/momotech/MLN/wiki/TabSegmentView-self-selectScale-number)(number scale)
 设置选中时放大比例

⚠️  在有必要修改时，尽量在创建完就进行设置

#### [selectScale](https://github.com/momotech/MLN/wiki/TabSegmentView-number-selectScale)()
 获取选中时的放大比例

#### [tintColor](https://github.com/momotech/MLN/wiki/TabSegmentView-self-tintColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) tintColor)
 设置字体颜色

⚠️  该控件不支持颜色渐变

#### [tintColor](https://github.com/momotech/MLN/wiki/TabSegmentView-Color-tintColor)()
 获取当前设置的字体颜色

#### [selectedColor](https://github.com/momotech/MLN/wiki/TabSegmentView-self-selectedColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) selectedColor)
 设置选中tab字体颜色

#### [relatedToViewPager](https://github.com/momotech/MLN/wiki/TabSegmentView-self-relatedToViewPager-ViewPager-boolean)([ViewPager](https://github.com/momotech/MLN/wiki/ViewPager) viewPager, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 与ViewPager绑定，实现联动效果

⚠️  当前选中的索引数会同步给ViewPager

#### [setCurrentIndexAnimated](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setCurrentIndexAnimated-number-boolean)(number index, [boolean](https://github.com/momotech/MLN/wiki/boolean) animated)
 切换选中的标签索引

⚠️  默认无动画

#### [setTapTitleAtIndex](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTapTitleAtIndex-string-number)(string title, number index)
 修改某个标签索引的标题

#### [setTapBadgeNumAtIndex](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTapBadgeNumAtIndex-number-number)(number count, number index)
 设置某个标签的标注数

#### [setTapBadgeTitleAtIndex](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTapBadgeTitleAtIndex-string-number)(string badgeTitle, number index)
 设置标注文本

#### ~~setRedDotHiddenAtIndex(number index, boolean isShow)~~ [❌](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setRedDotHiddenAtIndex-number-boolean)
 改变红点状态

⚠️  该方法命名有歧义，目前已废弃，如有需求，请使用changeRedDotStatusAtIndex方法，参数一致

#### [changeRedDotStatusAtIndex](https://github.com/momotech/MLN/wiki/TabSegmentView-self-changeRedDotStatusAtIndex-number-boolean)(number index, [boolean](https://github.com/momotech/MLN/wiki/boolean) isShow)
 改变红点状态

#### [setTabSelectedListener](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTabSelectedListener-function)(function callback)
 设置标签切换后的回调

⚠️  点击当前的不回调

#### [setItemTabClickListener](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setItemTabClickListener-function)(function callback)
 设置标签点击的回调

⚠️  该回调会在每一次点击后触发

#### [setAlignment](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setAlignment-TabSegmentAlignment)([TabSegmentAlignment](https://github.com/momotech/MLN/wiki/TabSegmentAlignment) alignment)
 设置控件的布局样式，默认居左

⚠️  该属性仅在标签占位小于总宽度的时候有效，而且居左布局基本无意义

#### [setTabSpacing](https://github.com/momotech/MLN/wiki/TabSegmentView-self-setTabSpacing-number)(number spacing)
 设置标签之间的间距，单位dp

#### [indicatorColor](https://github.com/momotech/MLN/wiki/TabSegmentView-self-indicatorColor-Color)([Color](https://github.com/momotech/MLN/wiki/Color) indicatorColor)
 设置indicator 颜色

